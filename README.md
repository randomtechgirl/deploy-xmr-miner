## Requirements

A running P2Pool node with its own monerod that the miner can read on port 3333. The payout wallet is configured on the P2Pool node, not on the miner.

## Build and start [XMRig](https://github.com/xmrig/xmrig) (Debian/Ubuntu):
```bash
sudo apt update -y \
  && sudo apt install git build-essential cmake libuv1-dev libssl-dev libhwloc-dev -y \
  && git clone https://github.com/xmrig/xmrig.git \
  && mkdir xmrig/build \
  && cd xmrig/build \
  && cmake .. \
  && make -j$(nproc) \
  && chmod +x xmrig \
  && ./xmrig -o <server_ip>:3333 -u x+50000 -p <rig_name>
```

## Huge Pages (recommended, noticeably more hashrate)

Reserve huge pages (lost after reboot):
```bash
sudo sysctl -w vm.nr_hugepages=1280
grep HugePages_ /proc/meminfo     # verify
```

Keep the setting after reboot:
```bash
echo "vm.nr_hugepages=1280" | sudo tee /etc/sysctl.d/99-hugepages.conf
grep HugePages_ /proc/meminfo      # verify
```

if `HugePages_Total` stays well below 1280, memory is too fragmented. Stop XMRig, then clear the cache and compact the memory and set the value again:

```bash
sync
echo 3 | sudo tee /proc/sys/vm/drop_caches
echo 1 | sudo tee /proc/sys/vm/compact_memory
sudo sysctl -w vm.nr_hugepages=1280
```

If this does not help, reboot. The value from `/etc/sysctl.d` is applied at boot.
