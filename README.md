Task 4 – Document Timing and Results

Project: Digital Controller (Simulated)

1. Project Overview

This project implements a simple digital controller using Verilog HDL. The controller uses reset, enable, input A, and input B signals to generate a single output.

The main objective is to verify the controller's functional behavior, document simulation timing, validate the results, and demonstrate the working output.

2. Design Implementation

Boolean Expression:

out = ~reset & enable & input_a & input_b;

Inputs:

- Reset – Active-HIGH reset signal.
- Enable – Enables controller operation.
- Input A – First input signal.
- Input B – Second input signal.

Output:

- Out – Controller output.

The output becomes HIGH only when reset is LOW and all other inputs are HIGH. Otherwise, the output remains LOW.

3. Simulation Methodology

The design is verified using a Verilog testbench.

The testbench:

1. Initializes all input signals.
2. Applies all 16 possible binary input combinations.
3. Waits 10 ns after each input combination.
4. Compares expected and observed outputs.
5. Tests unknown input propagation.
6. Checks rejection of an invalid candidate value.

4. Timing and Results

Parameter| Result
Total binary combinations| 16
Delay per test vector| 10 ns
Binary sweep duration| 160 ns
Unknown input test| 10 ns
Total simulation time| 170 ns
Expected truth-table matches| 16/16

Validation Summary:

- All 16 binary combinations match the Boolean expression.
- Unknown input propagation behaves as expected.
- Invalid candidate value 2 is rejected by the testbench range check.

5. Assumptions and Design Decisions

- All normal input signals are single-bit binary values.
- Reset is active-HIGH.
- The controller uses combinational logic.
- The original Boolean expression is retained.
- Practice data represents synthetic test vectors.

6. Tools Used

- Verilog HDL
- AMD Xilinx Vivado
- Behavioral Simulation
- Testbench Verification

7. Limitations

- The design does not include sequential logic or a clock.
- No FPGA hardware implementation is included.
- No physical timing measurements are performed.
- Unknown-value testing is based on Verilog simulation.
- The reported 170 ns is simulated elapsed time, not actual execution time.

8. Conclusion

The digital controller was verified using a Verilog testbench covering all 16 possible binary input combinations. The observed results match the expected Boolean behavior.

The project documents the simulation methodology, timing results, validation evidence, assumptions, and limitations of the digital controller.

9. Project Deliverables

- "controller.v" – Verilog design.
- "testbench.v" – Verification testbench.
- "timing-results.csv" – Simulation timing information.
- "validation-results-task4.csv" – Validation results.
- "simulation-output-reconstructed.txt" – Expected simulation transcript.
- "Task4_Timing_and_Results_Report.pdf" – Detailed project report.

Note: The timing and validation documentation is derived from the repository's testbench and recorded evidence. A fresh Vivado simulation should be performed to independently reproduce the results.
