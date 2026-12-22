# Verification of 32 bit ALU and Coverage analysis
### Software Required:
- Linux terminal or Windows subsystem for Linux
- SystemVerilog simulator (Verilator used here)

## RTL code of 32 bit ALU (alu32.sv)
```verilog
module alu32 (
  input  logic [31:0] a,
  input  logic [31:0] b,
  input  logic [2:0]  opcode,
  output logic [31:0] result,
  output logic        zero,
  output logic        carry_out
);

  // Opcode definitions
  localparam logic [2:0] OP_ADD = 3'b000;
  localparam logic [2:0] OP_SUB = 3'b001;
  localparam logic [2:0] OP_AND = 3'b010;
  localparam logic [2:0] OP_OR  = 3'b011;
  localparam logic [2:0] OP_XOR = 3'b100;

  // 33-bit temporary signal to capture carry/borrow bit
  logic [32:0] arith_tmp;

  always_comb begin
    // Default assignments to prevent unintended latches
    result    = 32'h0000_0000;
    carry_out = 1'b0;
    arith_tmp = 33'd0;

    case (opcode)
      OP_ADD: begin
        arith_tmp = {1'b0, a} + {1'b0, b};
        result    = arith_tmp[31:0];
         carry_out = arith_tmp[32];
      end

      OP_SUB: begin
        arith_tmp = {1'b0, a} - {1'b0, b};
        result    = arith_tmp[31:0];
        carry_out = arith_tmp[32]; // Borrow flag
      end

      OP_AND: result = a & b;
      OP_OR:  result = a | b;
      OP_XOR: result = a ^ b;

      default: begin
        result    = 32'h0000_0000;
        carry_out = 1'b0;
      end
    endcase
  end

  // Zero flag asserts when the 32-bit result is all zeros
  assign zero = (result == 32'h0000_0000);

endmodule
```

## Testbench for functional verification (tb_alu32.sv)
```verilog
`timescale 1ns / 1ps

module tb_alu32;

  // 1. Testbench Signals
  logic        clk;
  logic [31:0] a;
  logic [31:0] b;
  logic [2:0]  opcode;
  logic [31:0] result;
  logic        zero;
  logic        carry_out;

  // Tracking variables
  int error_count = 0;
  int pass_count  = 0;

  // 2. Instantiate the Device Under Test (DUT)
  alu32 dut (
    .a         (a),
    .b         (b),
    .opcode    (opcode),
    .result    (result),
    .zero      (zero),
    .carry_out (carry_out)
  );
   // 3. Virtual Clock Generation (100 MHz / 10ns period)
  initial clk = 0;
  always #5 clk = ~clk;

  // 4. Functional Coverage Definition
  covergroup alu_cg @(posedge clk);

    cp_opcode: coverpoint opcode {
      bins add_op = {3'b000};
      bins sub_op = {3'b001};
      bins and_op = {3'b010};
      bins or_op  = {3'b011};
      bins xor_op = {3'b100};
      illegal_bins unused = {[3'b101:3'b111]};
    }

    cp_a: coverpoint a {
      bins zero     = {32'h0000_0000};
      bins max_val  = {32'hFFFF_FFFF};
      bins mid_vals = {[32'h0000_0001 : 32'hFFFF_FFFE]};
    }

    cp_b: coverpoint b {
      bins zero     = {32'h0000_0000};
      bins max_val  = {32'hFFFF_FFFF};
      bins mid_vals = {[32'h0000_0001 : 32'hFFFF_FFFE]};
    }
 cp_zero_flag: coverpoint zero {
      bins flag_cleared = {1'b0};
      bins flag_set     = {1'b1};
    }

    cp_carry_flag: coverpoint carry_out {
      bins carry_cleared = {1'b0};
      bins carry_set     = {1'b1};
    }

    // Cross Coverage: Every opcode with corner cases of A (5 * 3 = 15 bins)
    cross_op_a: cross cp_opcode, cp_a;

  endgroup

  alu_cg cg_inst;

  // 5. Golden Reference Model & Self-Checker Task
  task automatic drive_and_check(
    input logic [31:0] in_a,
    input logic [31:0] in_b,
    input logic [2:0]  in_op
  );
    logic [32:0] exp_tmp;
    logic [31:0] exp_result;
    logic        exp_zero;
    logic        exp_carry;
     // Drive inputs before the clock edge
    @(negedge clk);
    a      = in_a;
    b      = in_b;
    opcode = in_op;

    // Wait for combinational propagation & posedge sampling
    @(posedge clk);
    #1; // Small delay to read settled outputs

    // Calculate Expected (Golden) Outputs
    exp_tmp   = 33'd0;
    exp_carry = 1'b0;

    case (in_op)
      3'b000: begin // ADD
        exp_tmp    = {1'b0, in_a} + {1'b0, in_b};
        exp_result = exp_tmp[31:0];
        exp_carry  = exp_tmp[32];
      end
      3'b001: begin // SUB
        exp_tmp    = {1'b0, in_a} - {1'b0, in_b};
        exp_result = exp_tmp[31:0];
        exp_carry  = exp_tmp[32];
      end
      3'b010: exp_result = in_a & in_b; // AND
      3'b011: exp_result = in_a | in_b; // OR
      3'b100: exp_result = in_a ^ in_b; // XOR
      default: exp_result = 32'h0000_0000;
    endcase

    exp_zero = (exp_result == 32'h0000_0000);

    // Compare DUT vs Golden Model
    if ((result !== exp_result) || (zero !== exp_zero) || (carry_out !== exp_carry)) begin
      $error("[FAIL] op=%b a=%h b=%h | DUT: res=%h z=%b c=%b | EXP: res=%h z=%b c=%b",
             in_op, in_a, in_b, result, zero, carry_out, exp_result, exp_zero, exp_carry);
      error_count++;
    end else begin
      pass_count++;
    end
  endtask

  // 6. Stimulus Generation
  initial begin
    // Initialize signals and coverage
    a = 0; b = 0; opcode = 0;
    cg_inst = new();

    $display("--- Starting ALU Verification ---");
     // A. Directed Corner-Case Tests (Ensures 100% hit on boundary bins)
    for (int op = 0; op < 5; op++) begin
      drive_and_check(32'h0000_0000, 32'h0000_0000, op[2:0]); // Zero & Zero
      drive_and_check(32'hFFFF_FFFF, 32'hFFFF_FFFF, op[2:0]); // Max & Max
      drive_and_check(32'hFFFF_FFFF, 32'h0000_0001, op[2:0]); // Carry/Overflow trigger
      drive_and_check(32'h1234_5678, 32'h8765_4321, op[2:0]); // Mid-range values
    end

    // B. Constrained-Random Tests (50 iterations)
    repeat (100) begin
      logic [31:0] rand_a, rand_b;
      logic [2:0]  rand_op;

      // Randomize valid opcodes (0 to 4) and 32-bit operands
      void'(std::randomize(rand_a, rand_b, rand_op) with {
        rand_op inside {[3'b000 : 3'b100]};
      });

      drive_and_check(rand_a, rand_b, rand_op);
    end
     // 7. Final Report
    #10;
    $display("=========================================");
    $display("Simulation Complete!");
    $display("Passed Vectors      : %0d", pass_count);
    $display("Failed Vectors      : %0d", error_count);
    $display("Functional Coverage : %0.2f%%", cg_inst.get_coverage());
    $display("=========================================");

    if (error_count == 0)
      $display("STATUS: TEST PASSED");
    else
      $display("STATUS: TEST FAILED");

    $finish;
  end

endmodule
```
### Simulate with coverage flag in Verilator
```bash
verilator --binary --coverage -Wall -Wno-fatal alu32.sv tb_alu32.sv --top-module tb_alu32
./obj_dir/Vtb_alu32
```
<img width="460" height="182" alt="image" src="https://github.com/user-attachments/assets/2d02a9b9-2a6e-4fae-bc64-9c435ae4d5eb" />

### Check the coverage summary report
```bash
verilator_coverage --report summary coverage.dat
```
<img width="507" height="126" alt="image" src="https://github.com/user-attachments/assets/30387b64-2323-4959-9e24-5bb774f25843" />

### See annotated source code
Generate line-by-line annotated copies of your .sv files inside an annotated/ folder:<p>
```bash
verilator_coverage --annotate annotated --annotate-all coverage.dat
```
Open `annotated/tb_alu32.sv` and `annotated/alu32.sv` to see hit counts on the left margin:
- Whitespace ( ): Hit count met the minimum threshold.
- %: Missed or below threshold (shows exactly which bin or branch was not hit).

### Generate HTML report
You need to install `lcov` package for visualize coverage report in HTML.
```bash
sudo apt-get install -y lcov
```

```bash
verilator_coverage --write-info coverage.info coverage.dat
genhtml coverage.info --output-directory html_report
```
Open `html_report/index.html` in your browser to inspect the coverage bars visually <p>

<img width="952" height="207" alt="image" src="https://github.com/user-attachments/assets/602a745b-1f94-46d5-8661-32462912d4be" />
