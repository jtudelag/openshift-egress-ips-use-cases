# Extended Test Plan: VLAN CUDN Localnets with EgressIPs

This extends the base test plan (Test Cases 1-4 in README.md) which covers north-south traffic validation. The tests below focus on east-west (intra-cluster) communication and corner cases to ensure the complex networking setup does not break existing functionality.

## Pod (with EgressIP) to VM Communication Matrix

The following table covers all combinations of four key dimensions:

- **Namespace**: Pod and VM in the Same (S) or Different (D) namespace
- **VLAN**: EgressIP VLAN and VM CUDN VLAN are the Same (S) or Different (D)
- **Node**: Pod and VM run on the Same (S) or Different (D) node
- **EgressIP Node**: Pod runs on the node hosting the EgressIP (Y) or not (N)

**Key verification points for every row:**
1. Can the pod reach the VM?
2. What source IP does the VM see? (EgressIP, pod cluster IP, or node IP?)
3. Is traffic on the correct VLAN?

| # | NS | VLAN | Node | On EgressIP Node | What to Verify |
|---|-----|------|------|------------------|----------------|
| 5 | D | S | S | Y | Pod→VM connectivity. Source IP seen by VM. VLAN tag correctness. This is the baseline case matching the manifests in the repo. |
| 6 | D | S | S | N | Same as above but pod is on a non-egress node. Traffic is tunneled (GENEVE) to the egress node first, then exits on the VLAN. Verify extra hop does not break connectivity. |
| 7 | D | S | D | Y | Pod on egress node, VM on a different node. Traffic exits locally on the VLAN from the egress node. Verify L2 reachability across nodes on the same VLAN. |
| 8 | D | S | D | N | Pod NOT on egress node, VM on yet another node. Double hop: pod→(GENEVE)→egress node→VLAN→VM's node. Worst-case latency path. |
| 9 | D | D | S | Y | Pod and VM on same node but different VLANs. Requires L3 routing between VLANs (external router or inter-VLAN routing). Expect failure without a router. |
| 10 | D | D | S | N | Same as #9 but pod not on egress node. GENEVE tunnel + cross-VLAN. Expect failure without inter-VLAN routing. |
| 11 | D | D | D | Y | Different VLANs, different nodes. Pod on egress node. Needs external L3 routing between VLANs. |
| 12 | D | D | D | N | Different VLANs, different nodes, pod not on egress node. Most complex path. Needs external L3 routing. |
| 13 | S | S | S | Y | Same namespace, same VLAN, co-located, pod on egress node. Tests whether namespace sharing between EgressIP and CUDN selectors works. |
| 14 | S | S | S | N | Same namespace, same VLAN, co-located, pod NOT on egress node. |
| 15 | S | S | D | Y | Same namespace, same VLAN, different nodes, pod on egress node. |
| 16 | S | S | D | N | Same namespace, same VLAN, different nodes, pod NOT on egress node. |
| 17 | S | D | S | Y | Same namespace, different VLANs, co-located, pod on egress node. Cross-VLAN, needs L3 routing. |
| 18 | S | D | S | N | Same namespace, different VLANs, co-located, pod NOT on egress node. |
| 19 | S | D | D | Y | Same namespace, different VLANs, different nodes, pod on egress node. |
| 20 | S | D | D | N | Same namespace, different VLANs, different nodes, pod NOT on egress node. |

**Critical question for all same-VLAN rows:** Does OVN-Kubernetes apply EgressIP SNAT to traffic destined to a VM on a CUDN localnet that happens to be on the same VLAN as the EgressIP? The VM is reachable through the localnet bridge, which OVN may treat as "external" traffic (SNAT applies) or as "local" traffic (no SNAT). This must be validated empirically.

**Notes on "Same Namespace" rows (13-20):** These require the namespace to carry both the EgressIP selector label and the CUDN namespace selector label. This is a valid configuration but might have unexpected interactions if both selectors match and OVN applies conflicting policies.

## East-West Communication Tests

### Test Case 21: Pod (with EgressIP) to Pod (with EgressIP) — Same Namespace, Same Node

| Field | Value |
|-------|-------|
| **What** | Two pods with EgressIP in the same namespace communicate via pod IP |
| **Why** | EgressIP SNAT must NOT apply to east-west pod-to-pod traffic within the OVN overlay |
| **Expected Result** | Connectivity works. Destination pod sees the source pod's cluster IP (10.128.x.x), NOT the EgressIP. Traffic stays on the OVN overlay (GENEVE), no VLAN tagging involved. |

### Test Case 22: Pod (with EgressIP) to Pod (with EgressIP) — Same Namespace, Different Node

| Field | Value |
|-------|-------|
| **What** | Two pods with EgressIP in the same namespace, on different nodes, communicate via pod IP |
| **Why** | Verify OVN overlay (GENEVE tunneling) is unaffected by EgressIP configuration |
| **Expected Result** | Connectivity works. Destination pod sees source pod's cluster IP. Traffic traverses GENEVE tunnel between nodes. No VLAN tagging on this traffic. |

### Test Case 23: Pod (with EgressIP) to Pod (without EgressIP) — Different Namespace

| Field | Value |
|-------|-------|
| **What** | Pod with EgressIP communicates with a regular pod in a namespace without EgressIP |
| **Why** | Verify east-west traffic between namespaces is not affected by EgressIP |
| **Expected Result** | Connectivity works. Destination pod sees source pod's cluster IP, not EgressIP. Standard OVN overlay routing. |

### Test Case 24: Pod (without EgressIP) to Pod (with EgressIP) — Different Namespace

| Field | Value |
|-------|-------|
| **What** | A regular pod communicates with a pod that has EgressIP, in a different namespace |
| **Why** | Verify inbound east-west traffic to an EgressIP-enabled pod is unaffected |
| **Expected Result** | Connectivity works. The EgressIP-enabled pod sees the source pod's cluster IP. Response traffic from the EgressIP pod uses its cluster IP, not the EgressIP. |

### Test Case 25: VM to VM — Same CUDN Localnet, Same VLAN, Same Node

| Field | Value |
|-------|-------|
| **What** | Two VMs on the same CUDN localnet (same VLAN), running on the same node, communicate via their static IPs |
| **Why** | Validate Layer 2 connectivity within the same OVS bridge on a single node |
| **Expected Result** | Connectivity works. Traffic stays local to the node's OVS bridge (br-vms). Each VM sees the other's static IP. No GENEVE tunneling involved. |

### Test Case 26: VM to VM — Same CUDN Localnet, Same VLAN, Different Nodes

| Field | Value |
|-------|-------|
| **What** | Two VMs on the same CUDN localnet (same VLAN), running on different nodes, communicate via their static IPs |
| **Why** | Validate Layer 2 connectivity across nodes on the same VLAN via the physical network |
| **Expected Result** | Connectivity works. Traffic exits through br-vms on node A, traverses the physical switch (trunk port), enters br-vms on node B. VLAN tagged. Each VM sees the other's static IP. |

### Test Case 27: VM to VM — Different CUDNs, Different VLANs

| Field | Value |
|-------|-------|
| **What** | Two VMs on different CUDNs with different VLANs try to communicate |
| **Why** | Validate VLAN isolation — VMs on different VLANs must NOT have L2 reachability |
| **Expected Result** | No connectivity at Layer 2. VMs are isolated by VLAN. Communication only possible if an external router provides inter-VLAN routing. |

### Test Case 28: VM to Pod (with EgressIP) — Via Pod Cluster IP

| Field | Value |
|-------|-------|
| **What** | VM on CUDN localnet tries to reach a pod using the pod's cluster IP (10.128.x.x) |
| **Why** | The pod's cluster IP is on the OVN overlay, not routable from the physical/localnet network. This should fail unless specific routing exists. |
| **Expected Result** | No connectivity. The VM has no route to the OVN overlay pod network (10.128.0.0/14 or similar). The traffic is dropped or gets "no route to host". |

### Test Case 29: VM to Pod — Via Kubernetes Service (NodePort/LoadBalancer)

| Field | Value |
|-------|-------|
| **What** | VM on CUDN localnet reaches a pod by accessing a Kubernetes Service (NodePort or LoadBalancer) |
| **Why** | VMs on localnet cannot reach pods directly; Services are the supported path. Validate this works with the EgressIP/CUDN setup. |
| **Expected Result** | Connectivity works. The VM accesses the service through the node IP + NodePort. The pod receives the request. If the pod has EgressIP, the EgressIP does NOT affect inbound Service traffic. |

## Corner Cases and Resilience Tests

### Test Case 30: EgressIP Failover

| Field | Value |
|-------|-------|
| **What** | Cordon/drain (or power off) the node hosting the EgressIP and verify it migrates to another egress-assignable node |
| **Why** | EgressIP HA is critical. OVN-Kubernetes must reassign the EgressIP to another labeled node. |
| **Expected Result** | The EgressIP migrates to another node labeled `k8s.ovn.org/egress-assignable`. Pod egress traffic resumes using the same EgressIP from the new node. Short disruption (seconds) is acceptable. Verify with `oc get egressip` and by curling the external HTTP server. |

### Test Case 31: Gratuitous ARP on EgressIP Assignment/Failover

| Field | Value |
|-------|-------|
| **What** | Capture ARP traffic on the VLAN during EgressIP assignment or failover |
| **Why** | When an EgressIP moves to a new node, the new node must send a Gratuitous ARP (GARP) to update the L2 forwarding tables on the physical switch. Without GARP, the switch continues sending return traffic to the old node. |
| **Expected Result** | `tcpdump -e -i <INTERFACE> arp` on the external server (or a host on the same VLAN) shows a GARP for the EgressIP from the new node's MAC address. |

### Test Case 32: DNS Resolution from EgressIP Pods

| Field | Value |
|-------|-------|
| **What** | From a pod with EgressIP, resolve internal (Kubernetes service names) and external DNS names |
| **Why** | EgressIP SNAT must NOT interfere with DNS queries to CoreDNS (cluster-internal). DNS to external resolvers should use the EgressIP. |
| **Expected Result** | `nslookup kubernetes.default.svc.cluster.local` resolves correctly via CoreDNS. `nslookup example.com` resolves correctly. If using an external DNS server on the VLAN, verify the DNS query source IP is the EgressIP. |

### Test Case 33: Kubernetes Service Access from EgressIP Pods

| Field | Value |
|-------|-------|
| **What** | From a pod with EgressIP, access a ClusterIP service, a NodePort service, and the Kubernetes API |
| **Why** | EgressIP must only affect traffic leaving the cluster. Intra-cluster service routing (handled by OVN load balancers / kube-proxy) must remain functional. |
| **Expected Result** | `curl https://kubernetes.default.svc.cluster.local` works (API server reachable). ClusterIP and NodePort services are accessible. No EgressIP SNAT on this traffic. |

### Test Case 34: Default Pod Network (MachineNetwork) Unaffected

| Field | Value |
|-------|-------|
| **What** | Verify default network connectivity: pod-to-API server, node-to-node SSH, pod-to-external via default gateway (for pods WITHOUT EgressIP) |
| **Why** | The secondary interface OVS bridge, VLAN interfaces, and CUDN localnet must not disrupt the primary OVN br-ex and MachineNetwork. |
| **Expected Result** | All default network operations work: `oc` commands, node SSH, image pulls, pod scheduling, OVN overlay between nodes. No packet loss or routing anomalies on the primary network. |

### Test Case 35: NetworkPolicy and EgressIP Coexistence

| Field | Value |
|-------|-------|
| **What** | Apply a NetworkPolicy to the EgressIP namespace that denies all egress, then selectively allows it. Verify EgressIP behavior with each policy state. |
| **Why** | NetworkPolicies and EgressIP are both implemented in OVN-Kubernetes. They must compose correctly: NetworkPolicy should be evaluated BEFORE EgressIP SNAT. |
| **Expected Result** | With deny-all egress: pod cannot reach the external HTTP server (traffic blocked before SNAT). With allow egress to the HTTP server: traffic reaches the server with the EgressIP as source. NetworkPolicy does not interfere with EgressIP SNAT for allowed traffic. |

### Test Case 36: MTU and Large Payloads with VLAN Overhead

| Field | Value |
|-------|-------|
| **What** | Send large payloads from an EgressIP pod and a VM, near the MTU limit |
| **Why** | 802.1Q VLAN tagging adds 4 bytes to the Ethernet frame. If the physical interface MTU is 1500, VLAN-tagged frames become 1504 bytes. Depending on NIC and switch support for "baby giant" frames, this can cause silent drops or fragmentation. |
| **Expected Result** | `ping -M do -s 1472 <EXTERNAL_SERVER>` (1472 + 8 ICMP + 20 IP = 1500) from the pod succeeds. If it fails with "message too long", the VLAN MTU needs adjustment. Also test from the VM. Verify no fragmentation with `tcpdump`. |

### Test Case 37: Hairpin — Pod Curls Its Own EgressIP

| Field | Value |
|-------|-------|
| **What** | From a pod with EgressIP, curl a service listening on the EgressIP address itself (e.g., `curl http://<EGRESSIP>:8080`) |
| **Why** | Hairpin traffic (source = destination after SNAT) can cause routing loops or asymmetric paths in OVN. This is an edge case that should be understood. |
| **Expected Result** | Document the behavior: does it connect, timeout, or return an error? If the EgressIP is not assigned to the node the pod runs on (the EgressIP is on a different egress-assignable node), the behavior may differ. |

### Test Case 38: Pod Rescheduling Preserves EgressIP

| Field | Value |
|-------|-------|
| **What** | Delete the test pod and let it be recreated (via Deployment/ReplicaSet). Verify EgressIP applies to the new pod. |
| **Why** | EgressIP is namespace+label based, not tied to a specific pod instance. New pods matching the selector must get EgressIP immediately. |
| **Expected Result** | New pod gets EgressIP. Curl from the new pod shows the EgressIP as source on the external HTTP server. Works regardless of which node the pod lands on. |

### Test Case 39: EgressIP with Multiple Egress-Assignable Nodes

| Field | Value |
|-------|-------|
| **What** | Label multiple nodes as `k8s.ovn.org/egress-assignable` and configure multiple EgressIP addresses. Verify distribution and behavior. |
| **Why** | OVN-Kubernetes distributes EgressIPs across available nodes for HA and load balancing. Verify the distribution logic and that all EgressIPs work. |
| **Expected Result** | `oc get egressip -o yaml` shows EgressIPs distributed across multiple nodes. Pods on any node can use any of the assigned EgressIPs. External server logs show different EgressIPs as source for different connections (or the same, depending on OVN's selection logic). |

### Test Case 40: Node Reboot Recovery

| Field | Value |
|-------|-------|
| **What** | Reboot a worker node that hosts EgressIP and/or runs VMs on the CUDN localnet |
| **Why** | After reboot, NMState must reconcile the NNCP (OVS bridge, VLAN interface), OVN-Kubernetes must reassign EgressIPs, and VMs must recover CUDN connectivity. |
| **Expected Result** | During reboot: EgressIP migrates to another node (if available), VMs on the rebooted node become unavailable. After reboot: NNCP reconciles the bridge and VLAN interface, EgressIP either returns or stays on the failover node, VMs restart with correct CUDN connectivity and static IPs. |

### Test Case 41: NNCP Reconciliation After Manual Interface Deletion

| Field | Value |
|-------|-------|
| **What** | Manually delete the VLAN interface (`ip link del <VLAN_IFACE>`) on a node and verify NMState recreates it |
| **Why** | NMState/NNCP should reconcile desired state. If the VLAN interface disappears, EgressIP traffic on that node stops until it is recreated. |
| **Expected Result** | NMState detects the drift and recreates the VLAN interface within the reconciliation interval. EgressIP traffic resumes. Check `oc get nncp` for status. |

### Test Case 42: OVN-Kubernetes Pod Restart

| Field | Value |
|-------|-------|
| **What** | Delete the ovnkube-node pods (or restart the OVN-Kubernetes DaemonSet) and verify EgressIP and CUDN recover |
| **Why** | OVN-Kubernetes manages the OVN flows for EgressIP SNAT and CUDN localnet bridging. After restart, it must reprogram all flows. |
| **Expected Result** | Short disruption during restart. After OVN-K pods are back: EgressIP SNAT works (verify with curl), CUDN localnet VMs are reachable, OVN flows are correctly reprogrammed (`ovs-ofctl dump-flows br-vms` shows expected flows). |

### Test Case 43: VM Live Migration (OpenShift Virtualization)

| Field | Value |
|-------|-------|
| **What** | Live-migrate a VM on the CUDN localnet to another node |
| **Why** | During live migration, the VM's network connections must be preserved. The CUDN localnet interface must be recreated on the destination node with the same static IP and VLAN. |
| **Expected Result** | VM migrates successfully. Static IP on the CUDN interface is preserved. Connectivity to external servers and other VMs is maintained or restored within seconds. Verify with a long-running ping during migration. |

### Test Case 44: Host-Networked Pod Unaffected

| Field | Value |
|-------|-------|
| **What** | Deploy a pod with `hostNetwork: true` and verify it can reach external servers and VMs normally |
| **Why** | Host-network pods bypass the OVN overlay and use the node's network stack directly. EgressIP configuration must not interfere with host-network pod traffic. |
| **Expected Result** | Host-network pod reaches external servers using the node's IP (not an EgressIP). It can also reach VMs on the CUDN localnet via the node's routing table. No interference from EgressIP or CUDN configuration. |

### Test Case 45: Inbound Connection to EgressIP (Unsolicited)

| Field | Value |
|-------|-------|
| **What** | From an external host, try to initiate a TCP connection TO the EgressIP address (e.g., `curl http://<EGRESSIP>:8080` where 8080 is a service inside the pod) |
| **Why** | EgressIP is SNAT (source NAT for outbound). It is NOT DNAT (destination NAT for inbound). Unsolicited inbound connections to the EgressIP should NOT reach the pod. |
| **Expected Result** | Connection is refused or times out. The EgressIP is not a public-facing ingress mechanism. Only return traffic for connections initiated by the pod should work (conntrack/stateful NAT). |

### Test Case 46: Multiple EgressIP Resources on Different VLANs

| Field | Value |
|-------|-------|
| **What** | Create two EgressIP resources, each on a different VLAN, selecting different namespaces. Verify pods in each namespace use the correct EgressIP and VLAN. |
| **Why** | Validates that OVN-Kubernetes correctly separates EgressIP assignments per VLAN and namespace, with no cross-contamination. |
| **Expected Result** | Pods in namespace A egress on VLAN X with EgressIP-A. Pods in namespace B egress on VLAN Y with EgressIP-B. tcpdump confirms correct VLAN tags for each. No traffic leaks between VLANs. |

### Test Case 47: EgressIP Pod Communicates with VM While VM Simultaneously Sends External Traffic

| Field | Value |
|-------|-------|
| **What** | Generate concurrent traffic: pod (with EgressIP) curls VM, while the VM simultaneously curls an external HTTP server. Both on the same VLAN, same physical interface. |
| **Why** | The shared secondary interface (br-vms) carries both EgressIP traffic (pod→external and pod→VM) and CUDN localnet traffic (VM→external). Under concurrent load, verify no packet corruption, misrouting, or performance degradation. |
| **Expected Result** | Both traffic flows succeed. Pod reaches the VM with expected source IP. VM reaches the external server with its static IP. No errors, no packet loss. |

### Test Case 48: EgressIP Pod Accesses VM via CUDN Localnet IP — Source IP Verification

| Field | Value |
|-------|-------|
| **What** | From a pod with EgressIP, communicate with a VM using the VM's CUDN localnet static IP (on the same VLAN as the EgressIP). Specifically check what source IP the VM sees. |
| **Why** | This is the most ambiguous case in the architecture. The VM's localnet IP is reachable via the same bridge and VLAN as the EgressIP. OVN must decide whether this is "external" traffic (apply EgressIP SNAT) or "local/cluster" traffic (no SNAT). The answer determines whether pods and VMs on the same VLAN can communicate predictably. |
| **Expected Result** | Document the actual behavior. If EgressIP SNAT is applied: VM sees the EgressIP as source. If not: VM sees the pod's cluster IP (which the VM cannot reply to, breaking connectivity). Understanding this behavior is essential for designing the network architecture. |
