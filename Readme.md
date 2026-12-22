# Pre-built Open-source Toolchain Icarus Verilog, Yosys, Verilator for WSL / Ubuntu22.04
## Note: Make sure that you are using Ubuntu 22.04, not other versions. 
### You can check your Windows PC for installing Ubuntu through WSL (Windows Subsystem for Linux). If it is already installed, check the version of Ubuntu.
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
2. Download Binary from Release and place inside your home directory 
   - For Icarus Verilog: https://github.com/charlie2951/eda_tool_verification/releases/download/v1.0.1/iverilog-linux-x64.tar.gz
   - For Verilator: https://github.com/charlie2951/eda_tool_verification/releases/download/v1.0.2/verilator-ubuntu22.04.tar.gz
   - For Yosys tool: https://github.com/charlie2951/eda_tool_verification/releases/download/v1.0.0/yosys-linux-x64.tar.gz
     
4. Extract and Add to path

```bash
# 1. Extract the tar.gz archive into /opt (creates /opt/verilator)
tar -xzf ~/verilator-ubuntu22.04.tar.gz -C /home/subir/    #(change the name as per your home dir) 
# 2. Add to bashrc (change PATH as per your system, it should points to bin)
echo 'export PATH="/home/subir/verilator/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

```
Follow the same process for others

## Lab Exercise
1. [Coverage analysis of 32 bit ALU](https://github.com/charlie2951/eda_tool_verification/blob/main/lab/ALU_Verification.md)
