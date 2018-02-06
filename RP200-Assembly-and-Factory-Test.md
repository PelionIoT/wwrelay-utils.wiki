# Factory Assembly and test
The following document will guide you through the entire assembly, test and packaging of a WigWag RallyPoint 200. (RP200).
## Phase 1: component test and preparation
The first phase consists of testing each component piece.  For the RallyPoint 200 there are 3 components to test.
* cc2530 (6BEE) Radio Module
* BaseBoard V3
* Core Board V2
### CC2530
We need to test each CC2530 for response and transmission strength.  We can do this off the RallyPoint 200.  
- [ ] @Ni update this section
### BaseBoard
 In the future, we may develop a test harness that plugs into the headers of the core board and tests more of the functionality of the RP200 BaseBoard, however, for now we will:
 * Test the 24VAC functionality
 * Test the 24VDC functionality
 * prepare the DOG board for the later system
#### 24VAC test
- [ ] @Eric Ideas?
#### 24VDC test
- [ ] @Eric Ideas?
#### WATCHDOG AT841 preparation
Using the Atmel ICE, program the AT841 with the TSB boot loader with the Atmel ICE
1. Program the fuses!
![](assets/RP200-Assembly-and-Factory-Test-4a94d341.png)
2. program [tsb_tn841_a2a1.hex](https://github.com/WigWagCo/Atmel_Projects/blob/master/RP200_tsb_tn841_a2a1.hex) onto the chip.
![](assets/RP200-Assembly-and-Factory-Test-7dfc2550.png)
### CoreBoard
For the CoreBoard we will not do any component testing.  In the future, we may develop a test harness that plugs into the core board and tests all of its functionality.  However, for now we will only test the CoreBoard in the system test.
## Phase 2. Assembled Stack test
### Setup
1. BaseBoard preparation
  * Put the white pegs into the Base Board that holds up the Core board
  * Plug in two radios (yes 2, this is just for test)
  * Plug in the custom loopback cable to the RS485 ports
2. CoreBoard preparation
  * Put the Factory Installer SD Card into the Core Board
3. Plug the CoreBoard into the BaseBoard.  Don't connect the white risers
  4. It will be easier to discard a board if one should prove failed
  5. After a true pass, connecting the Core Board to the BaseBoard can indicate a successful pass.
