# VPN troubleshooting

Identify site-to-site or remote access, the VPN protocol, and the expected application flow. Record the initiating side, source and destination, protocol and ports, routing context, expected response, and time window. Use sanitized observations from both ends when available. Identify whether failures affect all traffic, one direction, a subnet, or only larger transfers.

For a non-IPsec VPN, use the vendor's protocol-specific authentication, session, route, and policy checks. For remote access, include address assignment, split routes, DNS, and user policy where relevant. Apply the [vendor reference rules](vendor-cli.md) before supplying commands or UI steps.

## IPsec decision path

Follow the first point where observed state diverges from the intended path. Use existing logs and counter differences over the same interval. Prefer an approved application flow over a generic connectivity probe.

1. **No IKE security association** - Check the route to the peer outside the tunnel, peer reachability, NAT traversal, IKE version, identities, authentication method, and compatible proposals. For certificates, check trust, validity, and clock alignment. Compare [negotiation errors](https://docs.paloaltonetworks.com/content/techdocs/en_US/network-security/ipsec-vpn/administration/troubleshooting/troubleshoot-your-ipsec-vpn-tunnel-connection/interpret-vpn-error-messages) from both ends without requesting keys.
2. **IKE established, expected IPsec association absent** - Determine whether traffic must trigger negotiation. Compare the IPsec proposals, PFS requirements, and negotiated traffic selectors or proxy IDs from opposite perspectives. Check the intended local and remote networks, protocol, and ports. For intermittent failures, correlate events with rekey times.
3. **Associations active, traffic missing** - For a route-based design, check the selected route, VRF, and tunnel interface. For a policy-based design, check policy order and traffic matches. In either case, check selectors, effective NAT, security policy, and return routing in the platform's processing order. Use [active-tunnel troubleshooting](https://networkingdocs.hpe.com/documentation/us/en/software/junos/vpn-ipsec/topics/task/troubleshoot-vpn-that-is-up-not-passing-traffic.html) to separate tunnel state from forwarding.
4. **Only large packets or transfers fail** - Compare small and large application flows on the same path. Check encapsulation overhead, path MTU discovery, fragmentation evidence, and TCP MSS where applicable. Consult [MTU and MSS guidance](https://www.cisco.com/c/en/us/support/docs/ip/generic-routing-encapsulation-gre/25885-pmtud-ipfrag.html) before proposing changes. Do not guess a global MTU or MSS value.

## Interpret directional evidence

| Observation for the same flow and interval | Next read-only check |
| --- | --- |
| Sender receives the flow but encryption counters stay flat | Check route, NAT, policy, and selector matching before encapsulation. |
| Sender encryption rises but peer decryption stays flat | Verify that both observations concern the same association and time window. Check transit delivery, NAT traversal, drops, and peer errors. |
| Peer decryption rises but the application sees nothing | Check the peer's post-decryption policy, forwarding path, and endpoint delivery. |
| Request arrives but an expected reply does not | Trace the reply from the endpoint through the reverse path. Check for asymmetric routing or NAT. |

Aggregate counters may include other flows. Treat them as clues until correlated with the affected traffic. For one-way services, verify delivery at the destination without requiring a reverse connection. Report the last confirmed stage, the first missing observation, and the next discriminating check. Avoid clearing associations, restarting tunnels, or changing policies during diagnosis without authorization for that action.
