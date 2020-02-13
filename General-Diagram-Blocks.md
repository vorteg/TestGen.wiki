### General Diagram Flow
![](https://user-images.githubusercontent.com/51211089/74487346-e0a85800-4e84-11ea-8600-60a5497c96de.png)
## Objective
This project is to create automated scripts for testing the validation products

## Steps Description
# 1. Automation System
     - Sends parameters to execute a validation test.
       Receives the flow status during execution validation test(Trace-back logs)  
# 2. Data Processing
     * Receives parameters from Automation System and translate them into a customized test flow.
# 3. Builder
     * Reads a database previously generated in Data Processing, then search and collect the necessary resources like "item blocks" and "utils" to build the customized test flow.
# 4. Executor
     * Module to pre-set the system where will be deploying the customized test flow and launch it
# 5. Smart Pass/Fail
     * Module where the customized test flow is defined as passed or failed.
# 6. Automation System
     * Receives results from Smart Pass/Fail module to finish the process

       
