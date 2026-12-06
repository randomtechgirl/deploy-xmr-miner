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
