## Introduction

On a Windows computer, all smart card-enabled applications communicate with smart cards via the system's PC/SC library, _winscard.dll_.
_winscard.dll_ internally communicates with the PC/SC service, which in turn communicates with the reader's driver, and finally the reader communicates with the card.

**API Monitor** is a free tool that lets you monitor and control Windows API calls made by applications and services. Using API Monitor, it is possible to view all WinSCard API function calls made by the application, including the APDUs exchanged with the card within `SCardTransmit`.

## Installing and configuring API Monitor

1. Download and unzip the portable API Monitor ZIP file from <http://www.rohitab.com/apimonitor>.
2. Amend the following API metadata XML files in the extracted _API_ folder (source: [MySmartLogon](https://www.mysmartlogon.com/knowledge-base/trace-apdu-on-windows/)) to make function call `dwDisposition` parameters symbolic and designate the variables that contain `SCardTransmit` APDU buffers' length.
    1. In _scard.h.xml_, add the following variable:  
        ```xml
        <!-- [SCARD_DISPOSITION] -->
        <Variable Name="[SCARD_DISPOSITION]" Type="Alias" Base="LONG">
            <Display Name="LONG" />
            <Enum>
                <Set Name="SCARD_LEAVE_CARD"   Value="0" />
                <Set Name="SCARD_RESET_CARD"   Value="1" />
                <Set Name="SCARD_UNPOWER_CARD" Value="2" />
                <Set Name="SCARD_EJECT_CARD"   Value="3" />
            </Enum>
        </Variable>
        ```
    2. In _winscard.xml_, amend the following three functions:
        ```xml
        <Api Name="SCardDisconnect">
            <Param Type="SCARDHANDLE" Name="hCard" />
            <Param Type="[SCARD_DISPOSITION]" Name="dwDisposition" /> <!-- replace type -->
            <Return Type="[SCARD_ERROR]" />
        </Api>
        <Api Name="SCardEndTransaction">
            <Param Type="SCARDHANDLE" Name="hCard" />
            <Param Type="[SCARD_DISPOSITION]" Name="dwDisposition" /> <!-- replace type -->
            <Return Type="[SCARD_ERROR]" />
        </Api>
        
        <Api Name="SCardTransmit">
            <Param Type="SCARDHANDLE" Name="hCard" />
            <Param Type="LPCSCARD_IO_REQUEST" Name="pioSendPci"/>
            <Param Type="LPCBYTE" Name="pbSendBuffer" Count="cbSendLength" /> <!-- add count -->
            <Param Type="DWORD" Name="cbSendLength" />
            <Param Type="LPSCARD_IO_REQUEST" Name="pioRecvPci" />
            <Param Type="LPBYTE" Name="pbRecvBuffer" PostCount="pcbRecvLength" /> <!-- add post count -->
            <Param Type="LPDWORD" Name="pcbRecvLength" />
            <Return Type="[SCARD_ERROR]" />
        </Api>
        ```

## Inspecting WinSCard API calls using API Monitor

1. Launch API Monitor, search for WinSCard in the _API Filter_ window and select all function calls:  
![image1](https://user-images.githubusercontent.com/44880/164785336-7a69fd7e-3d38-472f-9b46-ddd16a350a7a.png)
    - Note that you have launch either the 32-bit or 64-bit version of API Monitor to monitor 32-bit or 64-bit applications respectively.
    - Note that monitoring **Firefox version 99** fails with message "failed to load module in target process", however, monitoring Firefox version 93 succeeds.
2. Launch the smart card application you want to monitor, find it from the _Running Processes_ window you want to monitor, right-click on it and choose _Start Monitoring_:  
![image2](https://user-images.githubusercontent.com/44880/164785457-b6cb0f68-adc0-4e96-88e5-33d5b4e6683d.png)
3. Now you will see the WinSCard API calls in the monitor log window:  
![image5](https://user-images.githubusercontent.com/44880/164785542-b9420249-5112-465d-b9a3-08060b759869.png)
4. You can examine the call parameters in the _Parameters_ window, note that the `SCardTransmit` send and receive buffers can be expanded and examined as well:  
![image4](https://user-images.githubusercontent.com/44880/164785588-800ca3fa-a360-4e93-9032-c0adf457a17a.png)
5. When you click on the buffer field, it will be loaded into the _Hex buffer_ window, where you can see the buffer bytes in hexadecimal, copy and save the contents:  
![image3](https://user-images.githubusercontent.com/44880/164785633-a9a316c4-df95-490a-929b-ea6fb4a8f81a.png)
