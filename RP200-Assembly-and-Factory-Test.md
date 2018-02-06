# Factory Assembly and test
The following document will guide you through the entire assembly, test and packaging of a WigWag RallyPoint 200. (RP200).  It is highly recommended that you start with at least 10 of the following.  (The more of the following, the more you can test in parallel.)
- [x] 10 4GB SD cards
- [x] 10 USB drives (any size)
- [x] 10 24VAC terminal blocks connected to source
- [x] 10 24VDC terminal blocks connected to source
![](assets/RP200-Assembly-and-Factory-Test-d9f1ee37.png)

- [x] 10 USB to RS232 via RJ45 cables
![](assets/RP200-Assembly-and-Factory-Test-63a44d48.png)

- [x] 10 loopback RS485 setup cables
![](assets/RP200-Assembly-and-Factory-Test-0ae17e22.png)

## Phase 1: component test and preparation
The first phase consists of testing each component piece.  For the RallyPoint 200 there are 3 components to test.
1. cc2530 (6BEE) Radio Module
2. BaseBoard V3
3. Core Board V2
### 1. CC2530 testing
We need to test each CC2530 for response and transmission strength.  We can do this off the RallyPoint 200.  
:construction: @Ni update this section
### 2. BaseBoard testing
 In the future, we may develop a test harness that plugs into the headers of the core board and tests more of the functionality of the RP200 BaseBoard, however, for now we will:
 * Test the 24VAC functionality
 * Test the 24VDC functionality
 * prepare the DOG board for the later system
#### 1. 24VAC test
:construction: @Eric Ideas?
#### 2. 24VDC test
:construction: @Eric Ideas?
#### 3. WATCHDOG AT841 preparation
Using the Atmel ICE, program the AT841 with the TSB boot loader with the Atmel ICE
1. Program the fuses!
![](assets/RP200-Assembly-and-Factory-Test-4a94d341.png)
2. program [tsb_tn841_a2a1.hex](https://github.com/WigWagCo/Atmel_Projects/blob/master/RP200_tsb_tn841_a2a1.hex) onto the chip.
![](assets/RP200-Assembly-and-Factory-Test-7dfc2550.png)
### 4. CoreBoard testing
For the CoreBoard we will not do any component testing.  In the future, we may develop a test harness that plugs into the core board and tests all of its functionality.  However, for now we will only test the CoreBoard in the system test.
## Phase 2. Assembled Stack test
### 1. Setup step
1. Prepare BaseBoard
  * Plug in two radios (yes 2, this is just for test)
  * Plug in the custom loopback cable to the RS485 ports

2. Prepare CoreBoard
  * Put the Factory Installer SD Card into the Core Board
  * Plug the Ethernet Cable into the Ethernet port
  * Plug usb and USB to RS232/RJ45 cable into the vertical USB port and Serial port
![](assets/RP200-Assembly-and-Factory-Test-902f6c42.png)

3. Prepare Stack
  * Plug the CoreBoard into the BaseBoard.  Don't connect the white risers
![](assets/RP200-Assembly-and-Factory-Test-1ab51099.png)
     * It will be easier to discard a board if one should prove failed
     * After a true pass, connecting the CoreBoard to the BaseBoard can indicate a successful pass.
### 2. Test step
1. Apply power to the RallyPoint 200
2. Wait X seconds
3. Watch the Cloud LED.  Verify that you see:
   - [ ] Red LED
   - [ ] Green LED
   - [ ] Blue LED
4. Watch the Serial TX and RX leds... during the loopback test you will see activity on each one.
   - [ ] TX TOP LED
   - [ ] RX TOP LED
   - [ ] TX BOTTOM LED
   - [ ] RX BOTTOM LED
## Phase 3. Fully Assemble Relay
### Stage 1. Metal Prep
1. Install Rail headers onto the metal bottom
![](assets/RP200-Assembly-and-Factory-Test-453bab3d.png)
2. Install SMA antenna Connector onto the metal bottom
![](assets/RP200-Assembly-and-Factory-Test-a307a75d.png)
### Stage 2. BaseBoard Prep
1. Install TXRX LED light pipe into BaseBoard
![](assets/RP200-Assembly-and-Factory-Test-849fbdc8.png)
2. Install Cloud LED light pipe into BaseBoard
![](assets/RP200-Assembly-and-Factory-Test-d84995bf.png)
3. Install BaseBoard risers (that hold the CoreBoard)
![](assets/RP200-Assembly-and-Factory-Test-62b4e14e.png)
3. Install BaseBoard into Metal bottom
## Phase 4. QRCODE Print and Burn-In
In this Phase we will print the QR code for the RP200, verify final cloud connectivity, do burn in (time permitting)

:construction: @travis write the QR Code procedure

## Phase 5. Box packaging
:construction: @yang write the cardboard boxing procedure
