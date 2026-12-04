# verilog cheat sheet (ASIC World, parts I-II)

verilog describes hardware. blocks run **in parallel**, not top to bottom like software.

## module and ports
a module is a box: a name, ports, and logic inside.

```verilog
module my_block (
    input  wire       a,      // 1-bit in
    input  wire [7:0] data,   // 8-bit in
    output wire       y,      // driven by assign
    output reg  [7:0] q       // driven inside always
);
    // logic goes here
endmodule
```
port directions: `input`, `output`, `inout`.

## wire vs reg
| | `wire` | `reg` |
|---|---|---|
| what it is | a connection | a variable that holds its value |
| driven by | `assign` or a module output | `always` or `initial` |

`reg` does **not** automatically mean flip-flop. what you get depends on how the `always` block is written.

## assign vs always
```verilog
assign y = a & b;              // combinational, y is a wire

always @(*) begin              // combinational, z is a reg
    if (en) z = a;
    else    z = 1'b0;
end

always @(posedge clk) begin    // sequential, q is a reg
    q <= d;
end
```
- combinational: use `=`
- clocked: use `<=`
- `initial` runs once at time 0. testbenches only.
- don't drive the same signal from two places.

## if and case
```verilog
always @(*) begin
    case (sel)
        2'b00:   out = a;
        2'b01:   out = b;
        default: out = 1'b0;
    endcase
end
```
in combinational logic, assign the output on **every path** (`else`, `default`), or you can infer a latch.

## buses
```verilog
wire [7:0] bus;       // 8 bits, bit 7 is the MSB
bus[0]                // one bit
bus[7:4]              // upper 4 bits
{bus[3:0], bus[7:4]}  // concatenate (swaps the halves)
```
numbers are `width'base value`: `1'b1`, `8'hA5`, `4'd10`.

## operators
- logical `! && ||` gives true/false. bitwise `~ & | ^` works bit by bit.
- reduction: `&bus` ANDs all the bits together.
- shift `<< >>`, conditional `sel ? a : b`

## loops
`for`, `while`, `repeat` exist, mostly for testbenches. there's no `i++`, write `i = i + 1`.
