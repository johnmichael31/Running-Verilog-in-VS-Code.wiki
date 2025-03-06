Running Verilog in **VS Code** requires installing the right extensions and tools to compile and simulate Verilog code. Below is a step-by-step guide to setting up Verilog in VS Code.

---

### **🔧 Step 1: Install VS Code**
If you haven't already, download and install **Visual Studio Code (VS Code)** from [[here](https://code.visualstudio.com/)](https://code.visualstudio.com/).

---

### **📦 Step 2: Install Extensions for Verilog**
To write and run Verilog code in VS Code, install these extensions:

1. **Verilog-HDL/SystemVerilog**  
   - Go to **Extensions (Ctrl + Shift + X)**  
   - Search for **"Verilog-HDL/SystemVerilog"**  
   - Click **Install**  
   - This extension provides **syntax highlighting** and **basic linting** for Verilog.

---

### **🖥 Step 3: Install Icarus Verilog (Compiler & Simulator)**
To **compile and simulate** Verilog code, install **Icarus Verilog (iverilog)**:

#### **Windows:**
1. Download **Icarus Verilog** from [[here](https://bleyer.org/icarus/)](https://bleyer.org/icarus/).
2. Run the installer and complete the installation.
3. Add **Icarus Verilog** to the system **PATH** (if not added automatically):
   - Search for **Environment Variables** in Windows.
   - Edit **System Variables** → Find `Path` → Click **Edit**.
   - Add the Icarus Verilog installation path (e.g., `C:\iverilog\bin`).
   - Click **OK** to save.

---

### **📝 Step 4: Write a Simple Verilog Code**
Create a new **Verilog file** in VS Code:

1. Open VS Code.
2. Create a new folder for your project.
3. Inside the folder, create a file named **dff.v**.
4. Write the following Verilog code for a **D Flip-Flop**:

```verilog
module dff (
    input d,
    input clk,
    input rstn,
    output reg q
);
    always @(posedge clk) begin
        if (!rstn)
            q <= 0;
        else
            q <= d;
    end
endmodule
```

---

### **📝 Step 5: Write a Testbench**
Create a new file **tb_dff.v** in the same folder and add the following testbench:

```verilog
module tb;

    reg tb_clk;
    reg tb_d;
    reg tb_rstn;
    wire tb_q;

    dff uut (
        .clk(tb_clk),
        .d(tb_d),
        .rstn(tb_rstn),
        .q(tb_q)
    );

    // Generate Clock
    always #5 tb_clk = ~tb_clk;

    initial begin
        tb_clk = 0;
        tb_rstn = 0; tb_d = 0;
        #10 tb_rstn = 1; // Release reset
        #10 tb_d = 1;
        #10 tb_d = 0;
        #10 tb_d = 1;
        #50;
        $finish;
    end

    initial begin
        $dumpfile("dump.vcd");
        $dumpvars(0, tb);
    end
endmodule
```

---

### **▶ Step 6: Compile and Simulate**
#### **🛠 Compile the Verilog Code**
Open a **VS Code terminal** (`Ctrl + ~`) and navigate to your project folder.

Run the following command to compile the files:

```bash
iverilog -o dff_sim dff.v tb_dff.v
```

#### **🚀 Run the Simulation**
```bash
vvp dff_sim
```
If everything is correct, it should show output messages in the terminal.

---
