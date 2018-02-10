# Factory Assembly and test
The following document will guide you through the entire assembly, test and packaging of a WigWag RallyPoint 200. (RP200).  It is highly recommended that you start with at least 10 of the following.  (The more of the following, the more you can test in parallel.)
- [x] 10 4GB SD cards (be sure to have extra on hand!)
- [x] 10 USB drives (any size)
- [x] 10 24VAC terminal blocks connected to source
- [x] 10 24VDC terminal blocks connected to source
![](assets/RP200-Assembly-and-Factory-Test-d9f1ee37.png)

- [x] 10 USB to RS232 via RJ45 cables
![](assets/RP200-Assembly-and-Factory-Test-63a44d48.png)

- [x] 10 loopback RS485 setup cables
![](assets/RP200-Assembly-and-Factory-Test-0ae17e22.png)
- [x] Visual Inspection and checkoff sheet
![](assets/RP200-Assembly-and-Factory-Test-7a629f7d.png)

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
  * prepare all the SD Cards. It is suggested that you burn at least 10 SD cards with the test firmware.  
  ![](assets/RP200-Assembly-and-Factory-Test-a729145d.png)
## Phase 2. Assembled Stack test
In the phase 2 system test, the following components are automatically tested by the SD card test system.  

* The button
* The emmc
* The eeprom
* The RS485 Ports
* USB Port Functionality
* the Ethernet Port
* the serial connection to the radio boards

Moroever, the following this phase has visual inspection of the leds (TX, RX, TX, RX, and cloud) (edited)

IF the test passes, then the following will happen
- The EMMC receives the final image **WHEN** all the tests past
- The EEPROM receives its cloud keys from the network **WHEN** all the tests past

### 1. Setup step
1. Prepare BaseBoard
  * Plug in two radios (yes 2, this is just for test)
  * Plug in the custom loopback cable to the RS485 ports

2. Prepare CoreBoard
  * Put the Factory Installer SD Card into the Core Board
  * Plug the Ethernet Cable into the Ethernet port
  * Plug in a blank ext4 formatted USB key into the usb port
![](assets/RP200-Assembly-and-Factory-Test-17bfa3c4.png)

3. Prepare Stack
  * Plug the CoreBoard into the BaseBoard.  Don't connect the white risers
![](assets/RP200-Assembly-and-Factory-Test-1ab51099.png)
     * It will be easier to discard a board if one should prove failed
     * After a true pass, connecting the CoreBoard to the BaseBoard can indicate a successful pass.
   * The final stack will look like this:
![](assets/RP200-Assembly-and-Factory-Test-32043238.png)
### 2. Test step
1. Apply power to the RallyPoint 200
1. Wait approximately 45 seconds
1. Watch the Cloud LED.  You should see the led cycle 1 time from **RED** -> **Green** -> **Blue** -> **Yellow**
- [ ] Red LED
- [ ] Green LED
- [ ] Blue LED
- [ ] Yellow LED
1. Wait 30 more seconds
1. You should see the led blink **PINK**
- [ ] Pink LED
1. Once you see a **PINK** blinking led, hold the relay button in for up to 8 seconds.  You should see the LED transition to Yellow, then to a **RED** ->  **GREEN** -> **BLUE** cycle
1. Next, Watch the Serial TX and RX leds... during the loopback test you will see activity on each one.  Confirm you see each one.
   - [ ] TX TOP LED
   - [ ] RX TOP LED
   - [ ] TX BOTTOM LED
   - [ ] RX BOTTOM LED
1. After you have completed your visual inspections, the rest of the tests are automatic.   Simply wait for the test to finish.  If you get a **RED** solid LED, the test Failed.  If you get a **GREEN** led it is a pass.
2. As the test goes, you can login to slack and watch the progress.  Take a look at the **hardware-qa** and the **hardware-qa-logs** channels.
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
