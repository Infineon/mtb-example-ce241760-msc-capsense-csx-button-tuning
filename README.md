# PSOC&trade; 4: Tuning the MSC CAPSENSE&trade; CSX button 

This code example demonstrates how to use CAPSENSE&trade; middleware to detect a finger touch on a mutual capacitance-based button widget in PSOC&trade; 4 devices with a multi-sense converter (MSC). It also explains how to manually tune the mutual capacitance-based button for optimal reliability, power consumption, response time, and linearity using the CSX-RM sensing technique and the CAPSENSE&trade; Tuner GUI. Here,  CAPSENSE&trade; CSX represents the mutual capacitance sensing technique and RM represents the ratiometric method.

[View this README on GitHub.](https://github.com/Infineon/mtb-example-ce241760-msc-capsense-csx-button-tuning)

[Provide feedback on this code example.](https://cypress.co1.qualtrics.com/jfe/form/SV_1NTns53sK2yiljn?Q_EED=eyJVbmlxdWUgRG9jIElkIjoiQ0UyNDE3NjAiLCJTcGVjIE51bWJlciI6IjAwMi00MTc2MCIsIkRvYyBUaXRsZSI6IlBTT0MmdHJhZGU7IDQ6IFR1bmluZyB0aGUgTVNDIENBUFNFTlNFJnRyYWRlOyBDU1ggYnV0dG9uIiwicmlkIjoia29qbSIsIkRvYyB2ZXJzaW9uIjoiMS4wLjAiLCJEb2MgTGFuZ3VhZ2UiOiJFbmdsaXNoIiwiRG9jIERpdmlzaW9uIjoiTUNEIiwiRG9jIEJVIjoiQVVUTyIsIkRvYyBGYW1pbHkiOiJBVVRPIFBTT0MifQ==)


## Requirements


- [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) v3.5 or later (tested with v3.5)

>  **Note:** This code example requires ModusToolbox&trade; version 3.5 or later and is not backward-compatible with v2.4 or older versions.

- Board support package (BSP) minimum required version: 3.1.0
- Programming language: C
- Associated parts: [PSOC&trade; 4 HV (high voltage)](https://www.infineon.com/cms/en/product/microcontroller/32-bit-psoc-arm-cortex-microcontroller/32-bit-psoc-4-hv-arm-cortex-m0/)



## Supported toolchains (make variable 'TOOLCHAIN')

- GNU Arm&reg; Embedded Compiler v11.3.1 (`GCC_ARM`) – Default value of `TOOLCHAIN`
- Arm&reg; Compiler v6.22 (`ARM`)
- IAR C/C++ Compiler v9.50.2 (`IAR`)


## Supported kits (make variable 'TARGET')

- [PSOC&trade; 4 HVMS-64K Evaluation Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_psoc4-hvms-64k_lite/) (`KIT_PSOC4-HVMS-64K_LITE`) – Default value of `TARGET`
- [PSOC&trade; 4 HVMS-128K Evaluation Kit](https://www.infineon.com/cms/en/product/evaluation-boards/kit_psoc4-hvms-128k_lite/) (`KIT_PSOC4-HVMS-128K_LITE`)




## Hardware setup

This example uses the board's default configuration. See the kit user guide to ensure that the board is configured correctly.


## Software setup

See the [ModusToolbox&trade; tools package installation guide](https://www.infineon.com/ModusToolboxInstallguide) for information about installing and configuring the tools package.

This example requires no additional software or tools.


## Using the code example


### Create the project

The ModusToolbox&trade; tools package provides the Project Creator as both a GUI tool and a command line tool.

<details><summary><b>Use Project Creator GUI</b></summary>

1. Open the Project Creator GUI tool

   There are several ways to do this, including launching it from the dashboard or from inside the Eclipse IDE. For more details, see the [Project Creator user guide](https://www.infineon.com/ModusToolboxProjectCreator) (locally available at *{ModusToolbox&trade; install directory}/tools_{version}/project-creator/docs/project-creator.pdf*)

2. On the **Choose Board Support Package (BSP)** page, select a kit supported by this code example. See [Supported kits](#supported-kits-make-variable-target)

   > **Note:** To use this code example for a kit not listed here, you may need to update the source files. If the kit does not have the required resources, the application may not work

3. On the **Select Application** page:

   a. Select the **Applications(s) Root Path** and the **Target IDE**

      > **Note:** Depending on how you open the Project Creator tool, these fields may be pre-selected for you

   b. Select this code example from the list by enabling its check box

      > **Note:** You can narrow the list of displayed examples by typing in the filter box

   c. (Optional) Change the suggested **New Application Name** and **New BSP Name**

   d. Click **Create** to complete the application creation process

</details>


<details><summary><b>Use Project Creator CLI</b></summary>

The 'project-creator-cli' tool can be used to create applications from a CLI terminal or from within batch files or shell scripts. This tool is available in the *{ModusToolbox&trade; install directory}/tools_{version}/project-creator/* directory.

Use a CLI terminal to invoke the 'project-creator-cli' tool. On Windows, use the command-line 'modus-shell' program provided in the ModusToolbox&trade; installation instead of a standard Windows command-line application. This shell provides access to all ModusToolbox&trade; tools. You can access it by typing "modus-shell" in the search box in the Windows menu. In Linux and macOS, you can use any terminal application.

The following example clones the "[CAPSENSE CSX button tuning](https://github.com/Infineon/mtb-example-ce241760-msc-capsense-csx-button-tuning)" application with the desired name "CsxButtonTuning" configured for the *KIT_PSOC4-HVMS-64K_LITE* BSP into the specified working directory, *C:/mtb_projects*:

   ```
   project-creator-cli --board-id KIT_PSOC4-HVMS-64K_LITE --app-id mtb-example-ce241760-msc-capsense-csx-button-tuning --user-app-name CsxButtonTuning --target-dir "C:/mtb_projects"
   ```

The 'project-creator-cli' tool has the following arguments:

Argument | Description | Required/optional
---------|-------------|-----------
`--board-id` | Defined in the <id> field of the [BSP](https://github.com/Infineon?q=bsp-manifest&type=&language=&sort=) manifest | Required
`--app-id`   | Defined in the <id> field of the [CE](https://github.com/Infineon?q=ce-manifest&type=&language=&sort=) manifest | Required
`--target-dir`| Specify the directory in which the application is to be created if you prefer not to use the default current working directory | Optional
`--user-app-name`| Specify the name of the application if you prefer to have a name other than the example's default name | Optional

<br>

> **Note:** The project-creator-cli tool uses the `git clone` and `make getlibs` commands to fetch the repository and import the required libraries. For details, see the "Project creator tools" section of the [ModusToolbox&trade; tools package user guide](https://www.infineon.com/ModusToolboxUserGuide) (locally available at {ModusToolbox&trade; install directory}/docs_{version}/mtb_user_guide.pdf).

</details>



### Open the project

After the project has been created, you can open it in your preferred development environment.


<details><summary><b>Eclipse IDE</b></summary>

If you opened the Project Creator tool from the included Eclipse IDE, the project will open in Eclipse automatically.

For more details, see the [Eclipse IDE for ModusToolbox&trade; user guide](https://www.infineon.com/MTBEclipseIDEUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_ide_user_guide.pdf*).

</details>


<details><summary><b>Visual Studio (VS) Code</b></summary>

Launch VS Code manually, and then open the generated *{project-name}.code-workspace* file located in the project directory.

For more details, see the [Visual Studio Code for ModusToolbox&trade; user guide](https://www.infineon.com/MTBVSCodeUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_vscode_user_guide.pdf*).

</details>


<details><summary><b>Arm&reg; Keil&reg; µVision&reg;</b></summary>

Double-click the generated *{project-name}.cprj* file to launch the Keil&reg; µVision&reg; IDE.

For more details, see the [Arm&reg; Keil&reg; µVision&reg; for ModusToolbox&trade; user guide](https://www.infineon.com/MTBuVisionUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_uvision_user_guide.pdf*).

</details>


<details><summary><b>IAR Embedded Workbench</b></summary>

Open IAR Embedded Workbench manually, and create a new project. Then select the generated *{project-name}.ipcf* file located in the project directory.

For more details, see the [IAR Embedded Workbench for ModusToolbox&trade; user guide](https://www.infineon.com/MTBIARUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mt_iar_user_guide.pdf*).

</details>


<details><summary><b>Command line</b></summary>

If you prefer to use the CLI, open the appropriate terminal, and navigate to the project directory. On Windows, use the command-line 'modus-shell' program; on Linux and macOS, you can use any terminal application. From there, you can run various `make` commands.

For more details, see the [ModusToolbox&trade; tools package user guide](https://www.infineon.com/ModusToolboxUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mtb_user_guide.pdf*).

</details>


## Operation

1. Connect the board to your PC using the provided micro USB cable through the KitProg3 USB connector on J8, as shown in **Figure 1**.

   **Figure 1. Connecting KIT_PSOC4-HVMS-64K_LITE to a computer**

   <img src="images/kit_connection.jpg" alt="Figure 1"/>

2. Program the board using one of the following:

   <details><summary><b>Using Eclipse IDE</b></summary>

      1. Select the application project in the Project Explorer

      2. In the **Quick Panel**, scroll down, and click **\<Application Name> Program (KitProg3_MiniProg4)**
   </details>


   <details><summary><b>In other IDEs</b></summary>

   Follow the instructions in your preferred IDE

   </details>


   <details><summary><b>Using CLI</b></summary>

     From the terminal, execute the `make program` command to build and program the application using the default toolchain to the default target. The default toolchain is specified in the application's Makefile but you can override this value manually:
      ```
      make program TOOLCHAIN=<toolchain>
      ```

      Example:
      ```
      make program TOOLCHAIN=GCC_ARM
      ```
   </details>

3. After programming, the application starts automatically

4. To test the application, place your finger over the CAPSENSE&trade; button and observe the user LED turning on when touched and turning off when the finger is lifted

You can also monitor the CAPSENSE&trade; data using the CAPSENSE&trade; Tuner application:

### Monitor data using CAPSENSE&trade; Tuner

1. Launch the CAPSENSE&trade; Tuner application through the **Tools** section of the IDE Quick Panel.

   You can also run CAPSENSE&trade; Tuner standalone through *{ModusToolbox&trade; install directory}/ModusToolbox/tools_{version}/capsense-configurator/capsense-tuner*.
   
   In this case, after launching the application; select **File** > **Open** and open the *design.cycapsense* file of the respective application found in the *{Application root directory}/bsps/TARGET_\<BSP-NAME>/config* folder.

   See the [ModusToolbox&trade; user guide](https://www.infineon.com/ModusToolboxUserGuide) (locally available at *{ModusToolbox&trade; install directory}/docs_{version}/mtb_user_guide.pdf*) for options to launch CAPSENSE&trade; Tuner using CLI

2. Ensure the kit is in CMSIS-DAP bulk mode (KitProg3 status LED is on and not blinking). See [Firmware-loader](https://github.com/Infineon/Firmware-loader) to learn how to update the firmware and switch modes in KitProg3

3. In the Tuner application, select **Tools** > **Tuner Communication Setup** and then select the **UART** checkbox under **KitProg3** and configure the **Baud rate** as 115200.

   This is the same value set in the UART resource

   **Figure 2. Tuner communication setup parameters**

   <img src="images/tuner-comm-setup.jpg" alt="Figure 2"/>

4. Select **Communication** > **Connect** to establish a connection

   **Figure 3. Tuner Communication Setup parameters**

   <img src="images/tuner-connect.png" alt="Figure 3" width="400" />

5. Select **Communication** > **Start** to start data streaming from the device

   **Figure 4. Start tuner communication**

   <img src="images/tuner-start.png" alt="Figure 4" width="400" />

      This updates the **Widget/Sensor parameters** tab with the parameters configured in the *CAPSENSE&trade; Configurator* window. The tuner displays the data from the sensor in the **Widget View** and **Graph View** tabs.

6. Set the **Read Mode** to **Synchronized**. Navigate to the  **Widget View** tab, you should see the **Button0** widget highlighted in blue when you touch it

   **Figure 5. Widget view of CAPSENSE&trade; Tuner**

   <img src="images/tuner-widget-view.png" alt="Figure 5"/>

   In the **Graph View** tab, You can view the raw count, baseline, difference count and status for each sensor. For example, to view the sensor data for Button 1, select **Button1_Rx0** under **Button1**.

   **Figure 6. Graph view of CAPSENSE&trade; Tuner**

   <img src="images/tuner-graph-view-intro.png" alt="Figure 6"/>

7. Observe the **Widget/Sensor Parameters** section in the CAPSENSE&trade; Tuner window, as shown in **Figure 6**
      
8. Switch to the **SNR Measurement** tab for measuring the SNR and verify that the SNR is above 5:1, select **Button1** and **Button1_Rx0**, and then select **SNR Measurement** > **Acquire Noise**, as shown in **Figure 7**

   **Figure 7. CAPSENSE&trade; Tuner - SNR measurement: Acquire Noise**

   <img src="images/tuner-acquire-noise.png" alt="Figure 7"/>

9. Once the noise is acquired, place the metal finger at a position on the button and click **Acquire Signal**. Ensure that the metal finger remains on the button as long as the signal acquisition is in progress. Observe the SNR is above 5:1.

   The calculated SNR on this button is displayed, as shown in **Figure 8**. Based on your end system design, test the signal with a finger that matches the size of your normal use case. Typically, finger size targets are ~8 to 9 mm. Consider testing with smaller sizes that should be rejected by the system to ensure that they do not reach the finger threshold

   **Figure 8. CAPSENSE&trade; tuner - SNR measurement: Acquire Signal**

   <img src="images/tuner-acquire-signal.png" alt="Figure 8"/>


### Tuning procedure

<details><summary><b> Create a custom BSP for your board </b></summary>

1. Create a custom BSP for your board having any device, by following the steps given in [KBA231373](https://community.infineon.com/t5/Knowledge-Base-Articles/ModusToolbox-2-2-and-later-Make-a-Custom-BSP-KBA231373/ta-p/251107). In this code example, it was created for the CY8C4149AZI-S598 device

2. Open the *design.modus* file in the *{Application root directory}/bsps/TARGET_\<BSP-NAME>/config* folder obtained in the previous step and enable CAPSENSE&trade; to get the *design.cycapsense* file. CAPSENSE&trade; configuration can then be started from scratch as explained below.

</details>

The following steps explain how to tune the button widget: 

> **Note:** See the section "Selecting CAPSENSE&trade; hardware parameters" in the [PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide](https://www.infineon.com/AN85951) to learn about the considerations for selecting each parameter value.

**Figure 9. CSX button widget tuning flow**  

<img src="images/tuning-flowchart.png" alt="Figure 9" width="600" />


#### Stage 1. Set the initial hardware parameters

1. Connect the board to your PC using the provided USB cable through the KitProg3 USB connector

2. Launch the Device Configurator tool through Eclipse IDE for ModusToolbox&trade; via the **Tools** section in the **IDE Quick Panel**.

   You can also launch it in standalone mode from *{ModusToolbox&trade; install directory}/ModusToolbox/tools_{version}/device-configurator/device-configurator*. In this case, after opening the application, select **File** > **Open** and open the *design.modus* file of the respective application in the *{Application root directory}/bsps/TARGET_\<BSP-NAME>/config* folder.

   > **Note**: If you are using the custom BSP with the Empty PSOC&trade; 4 starter application, use *{Application root directory}/bsps/TARGET_\<BSP-NAME>/config* folder to open the *design.modus* file

3. In the [KIT_PSOC4-HVMS-64K_LITE](https://www.infineon.com/cms/en/product/evaluation-boards/kit_psoc4-hvms-64k_lite/), the button pins are connected to channel 0. Therefore, enable channel 0 in the Device Configurator, as shown in **Figure 10**, save the changes and close the window

   **Figure 10. Enable the MSC channel in the Device Configurator**

   <img src="images/device-configurator.png" alt="Figure 10"/>      

4. Launch the CAPSENSE&trade; Configurator tool in standalone mode via *{ModusToolbox&trade; install directory}/ModusToolbox/tools_{version}/capsense-configurator/capsense-configurator*. Select **File** > **Open** and open the *design.cycapsense* file of the respective application found in the *{Application root directory}/bsps/TARGET_\<BSP-NAME>/config* folder.

   > **Note**: If you are using the custom BSP with the empty PSOC&trade; 4 starter application, use *{Application root directory}/bsps/TARGET_\<BSP-NAME>/config* folder to open the *design.cycapsense* file.

   See the [ModusToolbox&trade; CAPSENSE&trade; Configurator tool guide](https://www.infineon.com/ModusToolboxCapSenseConfig) for step-by-step instructions on how to configure and launch CAPSENSE&trade; in ModusToolbox&trade;

5. Go to the **Basic** tab and observe the two button widgets **Button0** and **Button1** configured as CSX-RM (mutual capacitance)

   **Figure 11. CAPSENSE&trade; Configurator - Basic tab**

   <img src="images/basic-settings.png" alt="Figure 11"/>


6. Navigate to the **Advanced** > **General** and set:

   - **Scan mode:** INTR driven
   - **Sensor connection method:** AMUXBUS

     Use AMUXBUS if your design has few number of sensors or if the sensors are connected to AMUXBUS pins.

     >  **Note:** For sensors using **CSX-RM** sensing mode with **CTRLMUX** as sensor connection method refer to the [Touchpad code example](https://github.com/Infineon/mtb-example-psoc4-msc-capsense-csx-touchpad-tuning).

   - **Modulator clock divider:** 1 – to obtain the maximum available modulator clock frequency as recommended in the [CAPSENSE&trade; design guide](https://www.infineon.com/AN85951). 

      > **Note:** The modulator clock frequency can be set to 48000 kHz only after changing the IMO clock frequency to 48 MHz, since the modulator clock is derived from the IMO clock. Perform the following:

       1. Under the **System** tab in the **Device Configurator** tool, select **System Clocks** > **Input** > **IMO** 
    
       2. Select **48** from the **Frequency (MHz)** dropdown list
   
   - **Number of init sub-conversions:** Set based on the hint shown when you hover over the edit box. Retain the default value (will be set in **Stage 3**) 

   - Check the **Enable self-test library** selection. This is required for sensor capacitance measurement using BIST
   
   - Retain the default settings for all filters. You can enable the filters later depending on the signal-to-noise ratio (SNR) requirements in **Stage 4**
   
      The filters are used to reduce the peak-to-peak noise. Using the filters will result in higher scan time.

      **Figure 12. CAPSENSE&trade; Configurator - General settings**

      <img src="images/advanced-general-settings.png" alt="Figure 12"/>

      > **Note:** Each tab has a **Restore Defaults** button to restore the parameters of that tab to their default values.


7. Go to the **CSX Settings** tab and make the following changes:

   - **Inactive sensor connection:** Ground

   - **Number of reported fingers:** 2 – for two-finger detection

   - Select **Enable CDAC auto-calibration** and **Enable compensation CDAC**

   This helps achieve the required CDAC calibration levels (40% of maximum count) for all the sensors in the widget while maintaining the same sensitivity across the sensor elements

   **Figure 13. CAPSENSE&trade; Configurator - Advanced CSX settings**

   <img src="images/advanced-csx-settings.png" alt="Figure 13"/>


8. Go to the **Widget Details** tab. Select **Button0** and **Button1** from the left pane and set the following:

   - **Tx clock divider:** Retain default value (will be set in **Stage 3**)

   - **Clock source:** Direct

      > **Note:** Spread spectrum clock (SSC) or PRS clock can be used as a clock source to deal with EMI/EMC issues.

   - **Number of sub-conversions:** 128

     100 is a good starting point to ensure a fast scan time and sufficient signal. This value is adjusted later as required in **Stage 4**

   - **CDAC dither mode:** Manual 

   - **Finger Threshold:** 200

   - **Noise Threshold:** 80

   - **Negative Noise Threshold:** 80 

   - **Hysteresis:** 20

These values reduce the influence of baseline on the sensor signal, which helps obtain the true difference count. Retain the default values for all other threshold parameters, these parameters are set in **Stage 5**.

**Figure 14. CAPSENSE&trade; Configurator - Widget details tab under the Advanced tab**  
      
 <img src="images/advanced-widget-settings.png" alt="Figure 14" />

9. Go to the **Scan Configuration** tab to select the pins and scan slots. Perform the following:

   - Configure the channel for the button electrodes using the dropdown menu. As shown in **Figure 15**, the button needs to be equally distributed between Channel 0

   - Configure pins for the electrodes using the dropdown menu

   - Configure the scan slots using the **Auto-assign slots** option or each sensor is allotted a scan slot based on the entered slot number

      The summary section in the **Scan Configuration** tab is an indication of the distribution of scan of the sensor in each slot. Each slot allows simultaneous scanning of Channel 0 if the Tx clock divider and the number of sub-conversions are the same.  The basic recommendation for slot selection is to enter the slot number applicable, which might help achieve a lower scan time by parallel scanning.

      In CSX-RM sensing method, the Rx pin is scanned for each button. In the [KIT_PSOC4-HVMS-64K_LITE](https://www.infineon.com/cms/en/product/evaluation-boards/kit_psoc4-hvms-64k_lite/), the Rx pin in Channel 0 is shared between Button 0 and Button 1. Therefore, the summary section in the **Scan Configuration** tab shows that Channel 0 is highlighted in Slot 0, and Slot 1 shows that Channel 0 is scanned.

      > **Note:** See [AN85951 – PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide](https://www.infineon.com/AN85951) for more details on scan slot allotment rules.

   - Check the notice list for warning or errors

   **Figure 15. Scan Configuration tab**

   <img src="images/scan-configuration.png" alt="Figure 15"/>

10. Click **Save** to apply the settings


#### Stage 2: Measure the parasitic capacitance (Cp)

Use one of the following options to determine the Cp of the sensor:

   - **Option 1: Using the BIST API in CAPSENSE&trade; middleware**

   - **Option 2: Using the LCR meter**
   
**Option 1: Using the BIST API in CAPSENSE&trade; middleware**

For this process, ensure that you have enabled the **Enable self-test library** option in CAPSENSE&trade; Configurator. After you obtain the Cp value, you can disable this option.

1. Estimate the Cp of the Tx and Rx electrode using the `Cy_CapSense_MeasureCapacitanceSensorElectrode()` function in the firmware. The measured capacitance value is in femtofarad (fF)
   
2. Program the board in Debug mode.

   In the IDE, use the **\<Application Name> Debug (KitProg3)** configuration in the **Quick Panel**.

   For more details, see the "Program and Debug" section in the Eclipse IDE for ModusToolbox&trade; user guide: *{ModusToolbox&trade; install directory}/docs_{version}/mt_ide_user_guide.pdf*

3. Place a breakpoint after the capacitance measurement

4. In the **Expressions** window, add the Cp measurement variables: **tx0_cp**, **tx0_cp_staus**, **rx0_cp**, **rx0_cp_status**, **tx1_cp**, **tx1_cp_staus**, **rx1_cp** and **rx1_cp_status**.

   You can also read the measurement status through the return value of the function in the **Expressions** window

5. Click the **Resume** button (green arrow) to reach the breakpoint.

   > **Note:** The function return value reads `CY_CAPSENSE_BIST_SUCCESS_E` and the measurement variables provide the capacitance value of the sensor elements in **femtofarad**, as shown in **Figure 5**

6. Click the **Terminate** button (red box) to exit Debug mode

   **Figure 16. Cp measurement using BIST**

   <img src="images/debug-cp-measure.png" alt="Figure 16" />

**Option 2: Using the LCR meter**

Measure the Cp of the sensor electrode of the button using an LCR meter. The Cp should be measured between the sensor electrode (sensor pin) and the device ground.


#### Stage 3: Calculate and set the Tx clock frequency and Init sub-conversions

1. Calculate the maximum Tx clock frequency using **Equation 1**

   **Equation 1. Maximum Tx clock frequency**

   <img src="images/fsw-equation.png" alt="Equation 1"/>

   Where, C<sub>P_Tx</sub> and C<sub>P_Rx</sub> are the parasitic capacitances of the Tx and Rx electrodes respectively. This value is obtained from **Stage 2**.

   R<sub>Series_Cp_Tx</sub> and R<sub>Series_Cp_Rx</sub> is the total series resistance of the Tx and Rx electrodes respectively, which includes the 525 ohm pin internal resistance, external series resistance (in CY8CKIT-041S-MAX, it is 2 Kohm), and the trace resistance. Include the trace resistance if high-resistive material such as ITO or conductive ink is used. The external resistor is connected between the sensor Tx/Rx electrode pad and the device pin to reduce the radiated emission. ESD protection is built into the device.

2. The Tx clock divider value, as given by **Equation 2**, is obtained by dividing HFCLK (48 MHz) by **Maximum Tx clock frequency (kHz)** calculated and choosing the nearest ceiling Tx clock divider option in the Configurator
      
   **Equation 2. Tx clock divider**

   ![Equation 2](images/scd-equation.png)

   **Table 3. Tx clock divider settings in the Configurator**

   Development kit | Tx Cp (pF) | Rx Cp (pF) | R<sub>SeriesTx/Rx</sub> (ohm) | Maximum Tx clock frequency (kHz) | Tx clock divider setting in Configurator
    ----------------------------------------- | -- | -- | ------ | ---- | --
   KIT_PSOC4-HVMS-64K_LITE (Tx-P4.4, Rx-P4.6) | 24 | 23 | 2.525k | 1650 | 30
   KIT_PSOC4-HVMS-64K_LITE (Tx-P4.5, Rx-P4.7) | 28 | 23 | 2.525k | 1414 | 34

   > **Note:** 
   - If you are explicitly using the PRS or SSCx clock source to lower electromagnetic interference, ensure to select the Tx clock frequency that meets the conditions mentioned in the [ModusToolbox&trade; CAPSENSE&trade; Configurator guide](https://www.infineon.com/ModusToolboxCapSenseConfig) in addition to the above conditions. PRS and SSCx techniques spread the frequency across a range

   - Actual Tx clock frequency value is choosen so the divider is divisible by 2 in order to have both scan phases for equal durations

   **Table 4. Tx clock frequency settings for the KIT_PSOC4-HVMS-64K_LITE kit**

   Development kit                            | Tx clock divider 
   ------------------------------------------ | ----------------
   KIT_PSOC4-HVMS-64K_LITE (Tx-P4.4, Rx-P4.6) |  30
   KIT_PSOC4-HVMS-64K_LITE (Tx-P4.5, Rx-P4.7) |  34


3. The maximum set frequency should charge and discharge the sensor completely, which you can verify using an oscilloscope and an active probe. To view the charging and discharging waveforms of the sensor, probe at the sensors' Tx electrode (or as close as possible to the sensors), and not at the pins or resistor.

   An example of proper and improper charging of the sensor Tx electrode is shown in **Figure 17** and **Figure 18**. You can also use a passive probe, which adds an additional parasitic capacitance of around 15 pF, and thus the tuning may be not optimal.
   
   **Figure 17. Proper charge cycle of a sensor Tx electrode**

   <img src="images/csxrm-waveform.png" alt="Figure 17" width="400"/>

   **Figure 18. Improper charge cycle of a sensor Tx electrode**

   <img src="images/csxrm-waveform_improper.png" alt="Figure 18" width="400"/>

   Set the calculated value in CAPSENSE&trade; Configurator using the steps given in **Step 8** in **Stage 1**, which ensures the maximum Tx clock frequency (for good gain) while allowing the sensor capacitance to fully charge and discharge in each phase of the MSC CSX sensing method

4. Program the board

5. Fine-tune the Tx clock frequency

   1. Check the calibration pass/fail status from the return value of the `Cy_CapSense_Enable()` function  

   2. Launch CAPSENSE&trade; Tuner to monitor the CAPSENSE&trade; data and tune the CAPSENSE&trade; parameters
   
   See the [CAPSENSE&trade; tuner guide](https://www.infineon.com/ModusToolboxCapSenseTuner) for step-by-step instructions on how to launch and configure CAPSENSE&trade; Tuner in ModusToolbox&trade;

   3. Ensure that the following condition is satisfied for the selected Tx clock frequency:

      - The auto-calibrated reference CDAC value should be within the range (10/Compensation CDAC Divider) to 255 and Compensation CDAC values are in the range 1 to 255. Verify this once the initial hardware parameters are loaded into the device.

         > **Note:** If the reference CDAC value is equal to 1, ensure that the Compensation CDAC value is greater than or equal to 98

      - Click **Button0** in the **Widget Explorer** to view the Reference CDAC value in the Sensor Parameters window

      - Click each sensor element, for example, **Button0_Rx0** in the **Widget Explorer**, to view the Compensation CDAC in the **Sensor Parameters** window

      See the [CAPSENSE&trade; design guide](https://www.infineon.com/AN85951) for the recommended guidelines on valid CDAC range (with and without compensation) to result in calibration pass across multiple boards due to board-to-board variations

   **Figure 19. Widget Explorer - Button 0**

   <img src="images/tuner-cdac-setting-b0.png" alt="Figure 19" width="600"/>

   **Figure 20. Widget Explorer - Button 1**

   <img src="images/tuner-cdac-setting-b1.png" alt="Figure 20" width="600"/>

   4. If the above condition is not satisfied, fine tune the sense Tx clock divider to bring the CDAC value within range

      1. If the Reference CDAC value is not in the recommended range, increase or decrease the Tx clock divider in the Widget hardware parameters window.

         > **Note:** From the raw count equation (see [AN85951 – PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide](https://www.infineon.com/AN85951)), it is evident that increasing the Tx clock divider decreases the reference CDAC value for a given calibration percent and vice versa

      2. Click **To device** to apply the changes to the device as shown in **Figure 21**

         **Figure 21. Apply changes to the device**

         <img src="images/tuner-apply-settings.png" alt="Figure 21"/>
         
      3. Click each sensor element, for instance, **Button0** in the Widget explorer

      4. Observe the Reference CDAC value in the **Sensing parameters** section of the Widget Parameters window

      5. Repeat steps 1 to 4 until you obtain Reference CDAC and Compensation CDAC in the recommended range

   5. If the CDAC value is still not in the required range after fine tuning the Tx clock divider, then consider reducing the modulator clock frequency to 24 MHz. The Tx clock frequency is dervied from the modulator clock frequency. Thus, the corresponding Tx clock divider values needs to be updated

   6. Actual Tx clock frequency value is chosen so the divider is divisible by 2 in order to have all the 2 scan phases for equal durations

      > **Note:** As **Figure 19** and **Figure 20** show, CDAC values are in the recommended range. You can leave the Tx clock divider to the value as shown in **Step 2** of **Stage 3**

   7. Capture the raw counts of each sensor (as shown in **Figure 22**) and verify that they are approximately (+/-5%) equal to 40% of the Max Count. See [AN85951 – PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide](https://www.infineon.com/an85951) for the Max Count equation.

      > **Note:** Calibration may fail if the obtained raw count is not within the targetted range 

   **Figure 22. Verifying the raw count calibration level**

   <img src="images/tuner-graph-view.png" alt="Figure 22"/>

6. Calculate and set the **Number of init sub-conversions** using **Equation 3** 

   > **Note:** **Equation 3** considers the default values of Cmod = 2.2nF, Base % = 0.5 (50%), Auto-calibration % = 0.85 (85%). If you intend to change any value, see the [AN85951 – PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide](https://www.infineon.com/an85951) to calculate the required number of init sub-conversions

   **Equation 3: Number of init sub-conversions** 

   <img src="images/no-init-sub-conv.png" alt="Equation 3"/>

   Where,

   VDDA = 5 V

   Tx Clock Divider - Calculated in previous steps

   Cref<sub>code</sub> - Reference CDAC code obtained from previous steps after fine tuning Tx clock divider. If there are multiple CSX widgets, select the code with the least value

   Here, 
   
   Tx Clock Divider = 30
   Reference CDAC = 4
   VDDA = 5 V
   Number of init-sub conversions = 4 (from **Equation 3**) 

   Set these values in CAPSENSE&trade; Configurator, and reprogram and launch the tuner


#### Stage 4: Use CAPSENSE&trade; tuner to fine-tune for required SNR and refresh rate

1. Update the number of sub-conversions through these steps:

   1. Update the number of sub-conversions (N<sub>sub</sub>) directly in the **Widget/Sensor parameters** tab of the CAPSENSE&trade; Tuner

   2. Increase or decrease the number of sub-conversions by 10 and load the parameters to the device. The signal level is directly proportional to number of sub-conversion

2. Measure SNR as mentioned in the [Operation](#operation) Section, and tune until the minimum SNR of 5:1 and a signal count 50+ are achieved.
   
   Skip this step if the following conditions are met:
   - Measured SNR from the previous stage is greater than 5:1
   - Signal count > 50

3. If your system is very noisy (counts >20), perform the following to set the enable fitlers: 

   1. Open **CAPSENSE&trade; Configurator** from ModusToolbox&trade; Quick Panel and select the appropriate filter:

      **Figure 23. Filter settings in CAPSENSE&trade; Configurator**

      <img src="images/advanced-filter-settings.png" alt="Figure 23"/>

      > **Note:**

         - Add the filter based on the type of noise in your measurements. See [ModusToolbox&trade; CAPSENSE&trade; Configurator guide](https://www.infineon.com/ModusToolboxCapSenseConfig) for details

         - The current example has an SNR around 10:1 and so the filters are not enabled

   2. Reprogram the device to update the filter settings

   > **Note:**

   - Total scan time is equal to the sum of initialization time and the scan time given by **Equation 4**
   
      **Equation 4. Scan time**
   
      <img src="images/scantime-equation.png" alt="Equation 4" width="150"/>
   
   - Refresh rate is the reciprocal of the sum of the total scan time and processing time

4. If the Refresh rate meets your requirements, go to next step, otherwise fine tune the number of sub conversions


#### Stage 5: Use CAPSENSE&trade; Tuner to tune the threshold parameters

The software threshold is set for each widget based on the diff counts. Follow these steps for setting the threshold for one of the widgets: 

1. Switch to the **Graph View** tab and select **Button1**

2. Touch the sensor and monitor the touch signal in the **Sensor Signal** graph as shown in **Figure 25**. Place the metal finger at all possible positions and use the least signal for setting the software threshold. Also ensure to ground the metal finger

   **Figure 25. Sensor signal when the sensor is touched**

   <img src="images/tuner-diff-signal.png" alt="Figure 25"/>

3. When the signal is measured, set the thresholds according to the following recommendations:

   - **Finger threshold:** 80% of the signal

   - **Noise threshold:** 40% of the signal

   - **Negative noise threshold** = 40% of the signal

   - **Hysteresis:** 10% of the signal

   - **Debounce:** 3

4. Set the threshold parameters in the **Widget/Sensor parameters** section of CAPSENSE&trade; Tuner.

   **Figure 26. Widget threshold parameters**

   <img src="images/tuner-threshold-settings.png" alt="Figure 26" width="400"/>

5. Click **To device** and **To project** to apply the settings to the device and the project, as shown in **Figure 27**, and close the tuner. The change is updated in the *design.cycapsense* file and reflected in CAPSENSE&trade; Configurator.

   **Figure 27. Apply to project setting**

   <img src="images/tuner-apply-settings.png" alt="Figure 27"/>

6. Consider testing with metal finger with smaller sizes that should be rejected by the system to ensure that they do not reach the finger threshold. If your sensor is tuned correctly, you will observe the touch status go from 0 to 1 in the **Status** sub-window of the **Graph View** window as **Figure 28** shows. A successful tuning of the button is also indicated by the LED in the pioneer kit; the LED is turned on when the finger touches the button and turned off when the finger is removed

   **Figure 28. Sensor status in CAPSENSE&trade; Tuner**

   <img src="images/tuner-status.png" alt="Figure 28"/>

7. Close CAPSENSE&trade; Tuner and launch **CAPSENSE&trade; Configurator**. You should now see all the changes you made in CAPSENSE&trade; Tuner get reflected in **CAPSENSE&trade; Configurator**


   **Table 4. Software tuning parameters obtained based on sense for KIT_PSOC4-HVMS-64K_LITE**
  
   Parameter                |	 Button 0 | Button 1
   :--------                |:------    |:------
   Signal	                | 60	       | 60
   Finger threshold 	       | 48        | 48
   Noise threshold          | 24        | 24
   Negative noise threshold | 24        | 24
   Hysteresis	             | 6         | 6
   On debounce	             | 3         | 3
   Low baseline reset	    | 30        | 30


## Debugging

You can debug the example to step through the code.


<details><summary><b>In Eclipse IDE</b></summary>

Use the **\<Application Name> Debug (KitProg3_MiniProg4)** configuration in the **Quick Panel**. For details, see the "Program and debug" section in the [Eclipse IDE for ModusToolbox&trade; user guide](https://www.infineon.com/MTBEclipseIDEUserGuide).

</details>


<details><summary><b>In other IDEs</b></summary>

Follow the instructions in your preferred IDE.

</details>


## Design and implementation

The project contains two button widgets configured in CSX-RM sensing mode. See the [Tuning procedure](#tuning-procedure) section for step-by-step instructions to configure the other settings of **CAPSENSE&trade; Configurator**.

The project uses the [CAPSENSE&trade; middleware](https://github.com/Infineon/capsense) (see ModusToolbox&trade; user guide for more details on selecting a middleware). See [AN85951 – PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide](https://www.infineon.com/AN85951) for more details on CAPSENSE&trade; features and usage.

The [ModusToolbox&trade;](https://www.infineon.com/ModusToolbox) provides a GUI-based tuner application for debugging and tuning the CAPSENSE&trade; system. The **CAPSENSE&trade; Tuner** application works with EZI2C and UART communication interfaces. This project has an SCB block configured in EZI2C mode to establish communication with the on-board KitProg, which in turn enables reading the CAPSENSE&trade; raw data by the CAPSENSE&trade; Tuner. See [EZI2C - Peripheral settings](#resources-and-settings).

The CAPSENSE&trade; data structure that contains the CAPSENSE&trade; raw data is exposed to CAPSENSE&trade; Tuner by setting up the I2C communication data buffer with the CAPSENSE&trade; data structure. This enables the Tuner to access the CAPSENSE&trade; raw data for tuning and debugging CAPSENSE&trade;.

The successful tuning of the button is indicated by an LED in the pioneer kit; the LED is turned on when the finger touches the button and turned off when the finger is removed from the button.


### Steps to set up the VDDA supply voltage in Device Configurator

1. Launch the Device Configurator tool from the Quick panel

2. Go to the **System** tab. Select the **Power** resource, and set the VDDA value under **Operating conditions** as shown in **Figure 29** 

   **Figure 29. Setting the VDDA supply in the System tab of the Device Configurator**

   <img src="images/vdda-settings.png" alt="Figure 29"/> 


### Resources and settings

**Figure 30. UART settings**

<img src="images/uart-config.png" alt="Figure 30"/>

**Table 3. Application resources**

 Resource        |  Alias/object                 |    Purpose
 :--------       | :-------------                |  :------------
SCB (UART) (PDL) | CYBSP_UART                    | EZI2C slave driver to communicate with CAPSENSE&trade; Tuner
CAPSENSE&trade;  | CYBSP_MSC0                    | CAPSENSE&trade; driver to interact with the MSC hardware and interface the CAPSENSE&trade; sensors
Digital pin      | CYBSP_LED_BTN0,CYBSP_LED_BTN1 | To show the button operation

<br>

### Firmware flow

**Figure 31. Firmware flowchart**

<img src="images/firmware-flowchart.png" alt="Figure 31"/>

<br>


## Related resources

Resources  | Links
-----------|----------------------------------
Application notes  | [AN0034](https://www.infineon.com/row/public/documents/10/42/infineon-an0034-getting-started-with-psoc-4-hv-ms-mcus-in-modustoolbox-applicationnotes-en.pdf) – Getting started with PSOC&trade; 4 HV MS MCUs in ModusToolbox&trade;<br>  [AN85951](https://www.infineon.com/AN85951) – PSOC&trade; 4 and PSOC&trade; 6 MCU CAPSENSE&trade; design guide
Code examples  | [Using ModusToolbox&trade;](https://github.com/Infineon/Code-Examples-for-ModusToolbox-Software) on GitHub <br>  [Using PSOC&trade; Creator](https://www.infineon.com/cms/en/design-support/software/code-examples/psoc-3-4-5-code-examples-for-psoc-creator/)
Device documentation | [PSOC&trade; high voltage (HV) mixed signal (MS) automotive MCU 128K datasheets](https://www.infineon.com/assets/row/public/documents/10/49/infineon-cy8c41x7-psoc-4-high-voltage-hv-mixed-signal-ms-automotive-mcu-based-on-32-bit-arm-cortex--m0-datasheet-en.pdf) <br> [PSOC&trade; high voltage (HV) mixed signal (MS) automotive MCU 64K datasheets](https://www.infineon.com/assets/row/public/documents/10/49/infineon-cy8c41x5-cy8c41x6-psoc-4-high-voltage-hv-mixed-signal-ms-automotive-mcu-based-on-32-bit-arm-cortex--m0-datasheet-en-09018a9080d1ff70.pdf) <br>  [PSOC&trade; high voltage (HV) mixed signal (MS) MCU: PSOC&trade; HVMS-128K registers reference manuals](https://www.infineon.com/row/public/documents/10/57/infineon-psoc-high-voltagehvmixed-signal-msmcu-psoc-hvms-128k-registers-reference-manual-additionaltechnicalinformation-en.pdf) <br>  [PSOC&trade; high voltage (HV) mixed signal (MS) MCU: PSOC&trade; HVMS-64K registers reference manuals](https://www.infineon.com/content/dam/infineon/row/public/documents/10/57/infineon-psoc-4-high-voltagehvmixed-signalmsmcu-psoc4hvms-64k-registers-reference-manual-additionaltechnicalinformation-en.pdf) <br> [PSOC&trade; high voltage (HV) mixed signal (MS) MCU architecture reference manuals](https://www.infineon.com/assets/row/public/documents/10/57/infineon-psoc-high-voltage-hv-mixed-signal-ms-mcu-architecture-reference-manual-additionaltechnicalinformation-en.pdf)
Development kits | Select your kits from the [Evaluation board finder](https://www.infineon.com/cms/en/design-support/finder-selection-tools/product-finder/evaluation-board).
Libraries on GitHub  | [mtb-pdl-cat2](https://github.com/Infineon/mtb-pdl-cat2) – PSOC&trade; 4 Peripheral Driver Library (PDL)<br> [mtb-hal-cat2](https://github.com/Infineon/mtb-hal-cat2) – Hardware Abstraction Layer (HAL) library
Middleware on GitHub | [capsense](https://github.com/Infineon/capsense) – CAPSENSE&trade; library and documents
Tools  | [ModusToolbox&trade;](https://www.infineon.com/modustoolbox) – ModusToolbox&trade; software is a collection of easy-to-use libraries and tools enabling rapid development with Infineon MCUs for applications ranging from wireless and cloud-connected systems, edge AI/ML, embedded sense and control, to wired USB connectivity using PSOC&trade; Industrial/IoT MCUs, AIROC&trade; Wi-Fi and Bluetooth&reg; connectivity devices, XMC&trade; Industrial MCUs, and EZ-USB&trade;/EZ-PD&trade; wired connectivity controllers. ModusToolbox&trade; incorporates a comprehensive set of BSPs, HAL, libraries, configuration tools, and provides support for industry-standard IDEs to fast-track your embedded application development.

<br>


## Other resources

Infineon provides a wealth of data at [www.infineon.com](https://www.infineon.com) to help you select the right device, and quickly and effectively integrate it into your design.


## Document history

Document title: *CE241760* – *PSOC&trade; 4: Tuning the MSC CAPSENSE&trade; CSX button*

 Version | Description of change
 ------- | ---------------------
 1.0.0   | New code example
<br>



All referenced product or service names and trademarks are the property of their respective owners.

The Bluetooth&reg; word mark and logos are registered trademarks owned by Bluetooth SIG, Inc., and any use of such marks by Infineon is under license.

PSOC&trade;, formerly known as PSoC&trade;, is a trademark of Infineon Technologies. Any references to PSoC&trade; in this document or others shall be deemed to refer to PSOC&trade;.

---------------------------------------------------------

© Cypress Semiconductor Corporation, 2025. This document is the property of Cypress Semiconductor Corporation, an Infineon Technologies company, and its affiliates ("Cypress").  This document, including any software or firmware included or referenced in this document ("Software"), is owned by Cypress under the intellectual property laws and treaties of the United States and other countries worldwide.  Cypress reserves all rights under such laws and treaties and does not, except as specifically stated in this paragraph, grant any license under its patents, copyrights, trademarks, or other intellectual property rights.  If the Software is not accompanied by a license agreement and you do not otherwise have a written agreement with Cypress governing the use of the Software, then Cypress hereby grants you a personal, non-exclusive, nontransferable license (without the right to sublicense) (1) under its copyright rights in the Software (a) for Software provided in source code form, to modify and reproduce the Software solely for use with Cypress hardware products, only internally within your organization, and (b) to distribute the Software in binary code form externally to end users (either directly or indirectly through resellers and distributors), solely for use on Cypress hardware product units, and (2) under those claims of Cypress's patents that are infringed by the Software (as provided by Cypress, unmodified) to make, use, distribute, and import the Software solely for use with Cypress hardware products.  Any other use, reproduction, modification, translation, or compilation of the Software is prohibited.
<br>
TO THE EXTENT PERMITTED BY APPLICABLE LAW, CYPRESS MAKES NO WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, WITH REGARD TO THIS DOCUMENT OR ANY SOFTWARE OR ACCOMPANYING HARDWARE, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.  No computing device can be absolutely secure.  Therefore, despite security measures implemented in Cypress hardware or software products, Cypress shall have no liability arising out of any security breach, such as unauthorized access to or use of a Cypress product. CYPRESS DOES NOT REPRESENT, WARRANT, OR GUARANTEE THAT CYPRESS PRODUCTS, OR SYSTEMS CREATED USING CYPRESS PRODUCTS, WILL BE FREE FROM CORRUPTION, ATTACK, VIRUSES, INTERFERENCE, HACKING, DATA LOSS OR THEFT, OR OTHER SECURITY INTRUSION (collectively, "Security Breach").  Cypress disclaims any liability relating to any Security Breach, and you shall and hereby do release Cypress from any claim, damage, or other liability arising from any Security Breach.  In addition, the products described in these materials may contain design defects or errors known as errata which may cause the product to deviate from published specifications. To the extent permitted by applicable law, Cypress reserves the right to make changes to this document without further notice. Cypress does not assume any liability arising out of the application or use of any product or circuit described in this document. Any information provided in this document, including any sample design information or programming code, is provided only for reference purposes.  It is the responsibility of the user of this document to properly design, program, and test the functionality and safety of any application made of this information and any resulting product.  "High-Risk Device" means any device or system whose failure could cause personal injury, death, or property damage.  Examples of High-Risk Devices are weapons, nuclear installations, surgical implants, and other medical devices.  "Critical Component" means any component of a High-Risk Device whose failure to perform can be reasonably expected to cause, directly or indirectly, the failure of the High-Risk Device, or to affect its safety or effectiveness.  Cypress is not liable, in whole or in part, and you shall and hereby do release Cypress from any claim, damage, or other liability arising from any use of a Cypress product as a Critical Component in a High-Risk Device. You shall indemnify and hold Cypress, including its affiliates, and its directors, officers, employees, agents, distributors, and assigns harmless from and against all claims, costs, damages, and expenses, arising out of any claim, including claims for product liability, personal injury or death, or property damage arising from any use of a Cypress product as a Critical Component in a High-Risk Device. Cypress products are not intended or authorized for use as a Critical Component in any High-Risk Device except to the limited extent that (i) Cypress's published data sheet for the product explicitly states Cypress has qualified the product for use in a specific High-Risk Device, or (ii) Cypress has given you advance written authorization to use the product as a Critical Component in the specific High-Risk Device and you have signed a separate indemnification agreement.
<br>
Cypress, the Cypress logo, and combinations thereof, ModusToolbox, PSoC, CAPSENSE, EZ-USB, F-RAM, and TRAVEO are trademarks or registered trademarks of Cypress or a subsidiary of Cypress in the United States or in other countries. For a more complete list of Cypress trademarks, visit www.infineon.com. Other names and brands may be claimed as property of their respective owners.
