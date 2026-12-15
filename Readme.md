# Building Open-source Toolchain Icarus Verilog, Yosys, Verilator for WSL / Ubuntu22.04

### Steps
1. Install required packages <p>
```bash
sudo apt update
sudo apt install -y tcl libreadline8 libffi8 zlib1g
```

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  g++ make perl python3 zlib1g zlib1g-dev libfl2 z3 ccache lcov

```
2. Add to path

```bash
# 1. Unzip the GitHub artifact 
unzip verilator-ubuntu-22.04.zip 

# 2. Extract the tar.gz archive into /opt (creates /opt/verilator)
sudo tar -xzf ~/verilator-ubuntu22.04.tar.gz -C /opt
# 3. Add to bashrc
echo 'export PATH="/opt/verilator/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

```

