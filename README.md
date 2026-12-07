Download, Build and start [XMRig](https://github.com/xmrig/xmrig):
```bash
sudo apt update -y \
  && sudo apt install git build-essential cmake libuvl-dev libssl-dev libhwloc-dev -y \
  && git clone https://github.com/xmrig/xmrig.git \
  && mkdir xmrig/build \
  && cd xmrig/build \
  && cmake .. \
  && make -j$(nproc) \
  && chmod +x xmrig \
  && ./xmrig -o <server_ip> -u x+50000 -p github
```

Clear cache and compact memory:
```bash
sync
echo 3 | sudo tee /proc/sys/vm/drop_caches
echo 1 | sudo tee /proc/sys/vm/compact_memory
```

Huge Pages (need to set it every restart):
```bash
sudo sysctl -w vm.nr_hugepages=1280
grep HugePages_ /proc/meminfo
```

Huges Pages (keep after restart):
```bash
echo "vm.nr_hugepages=1280" | sudo tee /etc/sysctl.d/99-hugepages.conf
```
