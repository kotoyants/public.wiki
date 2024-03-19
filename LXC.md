### Memory
`pct config <id>`
`pct set <id> --memory 2048`
### Disk
`pct config <id>`
`pct resize <id> rootfs 32G`
### Fix issue with cpu/memory monitoring
`[Service]`
`ExecStart=/usr/bin/lxcfs -l /var/lib/lxcfs`
