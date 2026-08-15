# 4-Bit Ripple Carry Adder using Verilog

## 📌 Project Overview

This project implements a **4-bit Ripple Carry Adder (RCA)** using Verilog HDL.

A Ripple Carry Adder is a combinational circuit used to add two binary numbers.

The circuit is constructed by connecting four 1-bit Full Adders together.

The carry output of each Full Adder becomes the carry input of the next Full Adder.

---

## 🎯 Objective

The objective of this project is to design and verify a 4-bit Ripple Carry Adder using Verilog HDL.

The design demonstrates hierarchical module instantiation and carry propagation between multiple Full Adders.

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
4-Bit-Ripple-Carry-Adder/
│
├── README.md
├── src/
│   ├── full_adder.v
│   └── ripple_carry_adder_4bit.v
│
├── testbench/
│   └── tb_ripple_carry_adder_4bit.v
│
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal | Width | Description          |
| ------ | ----: | -------------------- |
| A      | 4-bit | First binary number  |
| B      | 4-bit | Second binary number |
| Cin    | 1-bit | Initial carry input  |
| Sum    | 4-bit | Addition result      |
| Cout   | 1-bit | Final carry output   |

---

## ⚙️ Working Principle

The circuit consists of four Full Adders:

```text
        A0 ─────┐
        B0 ─────┤
Cin ───────────► FA0 ───── S0
                  │
                  C1
                  │
        A1 ─────┐ │
        B1 ─────┤ │
               ─▼─┘
               FA1 ───── S1
                 │
                 C2
                 │
        A2 ─────┐ │
        B2 ─────┤ │
               ─▼─┘
               FA2 ───── S2
                 │
                 C3
                 │
        A3 ─────┐ │
        B3 ─────┤ │
               ─▼─┘
               FA3 ───── S3
                 │
                Cout
```

The carry propagates from the least significant bit toward the most significant bit.

---

## 📋 Example

Consider:

```text
    1111
  + 0001
  ------
   10000
```

Because the adder has only four Sum bits:

```text
Cout = 1
Sum  = 0000
```

Therefore:

```text
Cout Sum = 1 0000
```

which represents decimal `16`.

---

## 🧩 Hierarchical Design

The project uses a separate Full Adder module.

Four instances of the Full Adder are connected together:

```text
FA0 → FA1 → FA2 → FA3
```

The internal carry signals are:

```text
C1
C2
C3
```

---

## 🧪 Testbench

The testbench verifies several combinations including:

* Normal addition
* Carry generation
* Carry propagation
* Carry input
* Maximum 4-bit value

Example tests include:

```text
3 + 2     = 5
5 + 7     = 12
9 + 6     = 15
15 + 1    = 16
10 + 5 + 1 = 16
7 + 8     = 15
```

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o rca4_sim src/full_adder.v src/ripple_carry_adder_4bit.v testbench/tb_ripple_carry_adder_4bit.v
```

### Run

```bash
vvp rca4_sim
```

### Expected Output

```text
================================================
        4-BIT RIPPLE CARRY ADDER TEST
================================================
 A    B    CIN | COUT SUM
-----------------------------------------------
0011  0010    0  |  0   0101
0101  0111    0  |  0   1100
1001  0110    0  |  0   1111
1111  0001    0  |  1   0000
1010  0101    1  |  1   0000
0111  1000    0  |  0   1111
================================================
```

---

## 📚 Concepts Demonstrated

* Binary addition
* Full Adder
* Ripple Carry Adder
* Hierarchical Verilog design
* Module instantiation
* Carry propagation
* Combinational circuits
* 4-bit arithmetic
* Testbench development
* Functional verification

---

## ⚠️ Limitation

A Ripple Carry Adder is simple to design, but the carry must propagate through each Full Adder.

Therefore, the propagation delay increases as the number of bits increases.

This makes Ripple Carry Adders slower than architectures such as Carry Look-Ahead Adders.

---

## 🚀 Future Improvements

This project can be extended to:

* 8-bit Ripple Carry Adder
* 16-bit Ripple Carry Adder
* Carry Look-Ahead Adder
* Carry Select Adder
* Carry Skip Adder
* Parameterized Ripple Carry Adder
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module full_adder (
    input  wire a,
    input  wire b,
    input  wire cin,
    output wire sum,
    output wire cout
);

    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (b & cin) | (a & cin);

endmodule
```
```verilog
`timescale 1ns/1ps

module ripple_carry_adder_4bit (
    input  wire [3:0] a,
    input  wire [3:0] b,
    input  wire cin,
    output wire [3:0] sum,
    output wire cout
);

    // Internal carry signals
    wire c1;
    wire c2;
    wire c3;

    // Four Full Adders connected in ripple-carry configuration

    full_adder FA0 (
        .a(a[0]),
        .b(b[0]),
        .cin(cin),
        .sum(sum[0]),
        .cout(c1)
    );

    full_adder FA1 (
        .a(a[1]),
        .b(b[1]),
        .cin(c1),
        .sum(sum[1]),
        .cout(c2)
    );

    full_adder FA2 (
        .a(a[2]),
        .b(b[2]),
        .cin(c2),
        .sum(sum[2]),
        .cout(c3)
    );

    full_adder FA3 (
        .a(a[3]),
        .b(b[3]),
        .cin(c3),
        .sum(sum[3]),
        .cout(cout)
    );

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_ripple_carry_adder_4bit;

    reg [3:0] a;
    reg [3:0] b;
    reg cin;

    wire [3:0] sum;
    wire cout;

    // Instantiate the Design Under Test
    ripple_carry_adder_4bit DUT (
        .a(a),
        .b(b),
        .cin(cin),
        .sum(sum),
        .cout(cout)
    );

    initial begin

        $display("================================================");
        $display("        4-BIT RIPPLE CARRY ADDER TEST");
        $display("================================================");
        $display(" A    B    CIN | COUT SUM");
        $display("-----------------------------------------------");

        // Test 1: 3 + 2 = 5
        a = 4'b0011;
        b = 4'b0010;
        cin = 1'b0;
        #10;
        $display("%b  %b    %b  |  %b   %b",
                 a, b, cin, cout, sum);

        // Test 2: 5 + 7 = 12
        a = 4'b0101;
        b = 4'b0111;
        cin = 1'b0;
        #10;
        $display("%b  %b    %b  |  %b   %b",
                 a, b, cin, cout, sum);

        // Test 3: 9 + 6 = 15
        a = 4'b1001;
        b = 4'b0110;
        cin = 1'b0;
        #10;
        $display("%b  %b    %b  |  %b   %b",
                 a, b, cin, cout, sum);

        // Test 4: 15 + 1 = 16
        a = 4'b1111;
        b = 4'b0001;
        cin = 1'b0;
        #10;
        $display("%b  %b    %b  |  %b   %b",
                 a, b, cin, cout, sum);

        // Test 5: 10 + 5 + 1 = 16
        a = 4'b1010;
        b = 4'b0101;
        cin = 1'b1;
        #10;
        $display("%b  %b    %b  |  %b   %b",
                 a, b, cin, cout, sum);

        // Test 6: 7 + 8 = 15
        a = 4'b0111;
        b = 4'b1000;
        cin = 1'b0;
        #10;
        $display("%b  %b    %b  |  %b   %b",
                 a, b, cin, cout, sum);

        $display("================================================");

        $finish;

    end

endmodule
```
# 4-BIT RIPPLE CARRY ADDER SIMULATION RESULTS

## A       B       CIN | COUT  SUM

0011    0010      0  |  0    0101
0101    0111      0  |  0    1100
1001    0110      0  |  0    1111
1111    0001      0  |  1    0000
1010    0101      1  |  1    0000
0111    1000      0  |  0    1111

================================================
Simulation completed successfully.
==================================
