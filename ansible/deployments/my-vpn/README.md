# MyVPN secure deployment

This is the safe, provider-neutral deployment. It intentionally contains no
live IP addresses, SSH host keys, or WireGuard peer keys. Replace every
`CHANGE_ME` only after the controller and both VPS hosts are provisioned.

Deployment is blocked unless `VPN_GEN_ADMIN_IPV4_CIDRS` contains trusted
controller addresses. Keep `VPN_GEN_ALLOW_WORLD_SSH=false`.
