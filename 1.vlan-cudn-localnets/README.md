# VLAN CUDN Localnets with EgressIPs on the same secondary interface

| Use case complexity factors                                                              | 
| ----------------------------------------------------------------------------------- | 
| EgressIPs on secondary interfaces                                                   | 
| EgressIPs on VLAN interfaces (VLAN tagging for EgressIPs)                           |
| Sharing interface between EgressIPs and CUDN localnets with VLAN                    |

This scenario creates an OVS bridge on top of a secondary network interface on a bare metal cluster.

A secondary network interface is a network interface different than the main OpenShift nodes network interface,
that is governed by the default OVN br-ex bridge, where the OpenShift MachineNetwork happens.

Then on the same secondary interface we will create a VLAN interface with an IP assigned, required to carry OpenShift EgressIPs.

Finally we will create the necessary manifests to test this functionality: EgressIPs, CUDNs, VMs, demo application, etc.

## Prepare the Environment

0. Your switch ports conected to the uplink interface where CUDNs and VLAN interfaces are assigned, need to be configured in Trunk mode to allow multiple VLANs traffic.

1. Label the nodes that should carry EgressIPs:

   ```bash
   oc label node <WORKER_NODE> k8s.ovn.org/egress-assignable=""
   ```

2. Enable IP forwarding on the uplink interface of the VLAN. Apply the Tuned profile `manifests/2-tuned-profile-ip-forward.yaml`, which enables `net.ipv4.ip_forward=1` for all interfaces. Alternatively, you can enable it only for specific interfaces (e.g. `net.ipv4.conf.<INTERFACE>.forwarding=1`).

## Apply the Manifests

0. Adapt your manifest to your environment, check one by one to change things like IPs, VLAN IDs, labels, names, etc.

Apply the manifests in order:

1. **`manifests/1-nnc-bridge.yaml`** - NodeNetworkConfigurationPolicy that creates an OVS bridge (`br-vms`) on top of the secondary interface (`enp3s0`), with the OVN bridge-mapping required for CUDN localnets.

2. **`manifests/2-tuned-profile-ip-forward.yaml`** - Tuned profile that enables IP forwarding (`net.ipv4.ip_forward=1`) on worker nodes. Required for EgressIP traffic to be routed through the VLAN interface.

3. **`manifests/3-vlan-iface-worker-x.yaml`** - NodeNetworkConfigurationPolicy that creates a VLAN interface on the secondary interface with a static IP. This VLAN interface is required for EgressIP traffic.

4. **`manifests/4-cudn-localnet.yaml`** - ClusterUserDefinedNetwork (CUDN) of type Localnet, mapped to the `localnet-vms` bridge-mapping. It uses a namespace selector based on the VLAN label to attach namespaces to the network.

5. **`manifests/5-egressip.yaml`** - EgressIP resource that assigns egress IPs from the VLAN subnet. Uses a namespace selector and pod selector to control which traffic gets the egress IP.

6. **`manifests/6-ns-egress.yaml`** - Namespace (`test-egress`) labeled to match the EgressIP namespace selector.

7. **`manifests/7-pod-test-egress.yaml`** - Test pod in the `test-egress` namespace to verify EgressIP functionality.

8. **`manifests/8-ns-vms.yaml`** - Namespace (`test-vm-vlan-XX`) labeled to match the CUDN namespace selector, used for VMs attached to the CUDN localnet.

9. **`manifests/9-vm.yaml`** - OpenShift Virtualization VM (RHEL 9) with two networks: the default pod network and the CUDN localnet. Static IP configuration is provided via cloud-init on the CUDN interface.

## Test Plan

| # | What | Why | Expected Result |
|---|------|-----|-----------------|
| 1 | Pod egress traffic uses EgressIP as source | Validate EgressIP is applied to pod traffic | HTTP server sees the EgressIP as source IP |
| 2 | Pod egress traffic is VLAN tagged | Validate traffic leaves the cluster on the correct VLAN | tcpdump shows 802.1Q tag with VLAN XX |
| 3 | VM egress traffic uses its static IP as source | Validate VM on CUDN localnet reaches external networks with its own IP | HTTP server sees the VM static IP as source IP |
| 4 | VM egress traffic is VLAN tagged | Validate VM traffic leaves the cluster on the correct VLAN | tcpdump shows 802.1Q tag with VLAN XX |

### Sample HTTP Server
For the external HTTP server, a simple Python one-liner can be used:

```bash
python3 -m http.server 8080
```

### Test Case 1: Verify EgressIP from a Pod

From the `debug-egress` pod, curl an external HTTP server and verify that the source IP seen on the server side matches the configured EgressIP.

1. Open a remote shell into the debug pod:

   ```bash
   oc rsh -n test-egress debug-egress
   ```

2. From inside the pod, curl an external HTTP server:

   ```bash
   curl http://<EXTERNAL_HTTP_SERVER_IP>:<PORT>
   ```

3. On the external HTTP server side, check the access logs and verify that the source IP of the request matches one of the EgressIPs defined in `manifests/5-egressip.yaml`.

### Test Case 2: Verify Pod egress traffic is VLAN tagged

Verify that the egress traffic arriving at the external HTTP server is tagged with the correct VLAN ID. The external server must be connected to a trunk port so VLAN tags are preserved.

1. On the external HTTP server, capture traffic on the raw physical interface with layer 2 headers:

   ```bash
   tcpdump -e -i <INTERFACE> host <EGRESSIP> -nn
   ```

2. From the `debug-egress` pod, curl the external HTTP server:

   ```bash
   oc rsh -n test-egress debug-egress
   curl http://<EXTERNAL_HTTP_SERVER_IP>:<PORT>
   ```

3. In the `tcpdump` output, verify the 802.1Q VLAN tag matches the expected VLAN ID:

   ```
   ... vlan XX, ... <EGRESSIP> > <SERVER_IP>: ...
   ```

### Test Case 3: Verify VM traffic reaches the HTTP server with the static IP as source

From the VM connected to the CUDN localnet, curl an external HTTP server and verify that the source IP seen on the server side matches the VM's static IP.

1. Open a console to the VM:

   ```bash
   virtctl console -n test-vm-vlan-XX rhel9-test-vm-cudn
   ```

2. From inside the VM, curl the external HTTP server:

   ```bash
   curl http://<EXTERNAL_HTTP_SERVER_IP>:<PORT>
   ```

3. On the external HTTP server side, check the access logs and verify that the source IP matches the VM's static IP configured in `manifests/9-vm.yaml` (e.g. `10.200.XX.100`).

### Test Case 4: Verify VM egress traffic is VLAN tagged

Verify that the traffic from the VM arrives at the external HTTP server tagged with the correct VLAN ID. The external server must be connected to a trunk port so VLAN tags are preserved.

1. On the external HTTP server, capture traffic on the raw physical interface with layer 2 headers:

   ```bash
   tcpdump -e -i <INTERFACE> host <VM_STATIC_IP> -nn
   ```

2. From the VM, curl the external HTTP server:

   ```bash
   virtctl console -n test-vm-vlan-XX rhel9-test-vm-cudn
   curl http://<EXTERNAL_HTTP_SERVER_IP>:<PORT>
   ```

3. In the `tcpdump` output, verify the 802.1Q VLAN tag matches the expected VLAN ID:

   ```
   ... vlan XX, ... <VM_STATIC_IP> > <SERVER_IP>: ...
   ```
