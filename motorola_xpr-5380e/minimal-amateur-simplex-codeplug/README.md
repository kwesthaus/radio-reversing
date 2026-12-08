Start from a codeplug read of your radio so the hardware identifiers etc. are correct.

## Radio ID and Callsign
Radio ID from https://radioid.net/ . Should be different per radio.

CPS16: (Radio)->General Settings

![CPS16 screenshot of General Settings](screenshots/general_cps-basic.png)

XML: `<LTD_CODEPLUG>` -> `<APP_PARTITION>` -> `<RAD_CFG_CMP_TYPE_GRP>` -> `<RAD_CFG_CMP_TYPE>` -> `<RC_RADIOALIAS>`, `<RC_SUBSCRIBERID>`

## Buttons
You probably want the ability to enable/disable monitor, change channels, and change power levels. Enabling/disabling talkaround (simplex, as opposed to repeater) isn't necessary on channels that have the same TX and RX frequency.

CPS16: (Radio)->Buttons

![CPS16 screenshot of Buttons](screenshots/buttons_cps-basic.png)

XML: `<LTD_CODEPLUG>` -> `<APP_PARTITION>` -> `<CBM_CMP_TYPE_GRP>` -> `<CBM_CMP_TYPE>`

## Virtual Channels (Digital only)
Commonly known as talkgroups. Needs to match other radios; 99 is the standard value people use for simplex contacts.

CPS16: (Radio)->Contacts->Digital

![CPS16 screenshot of Digital Contacts](screenshots/contacts_cps-basic.png)

XML: `<LTD_CODEPLUG>` -> `<APP_PARTITION>` -> `<DIGITAL_UCL_DLH_TYPE_GRP>` -> `<DIGITAL_UCL_DLT_TYPE>` -> `<DIGITAL_UCL_DLL_TYPE>` -> `<DU_CALLLSTID>`, `<DU_CALLALIAS>`, `<DU_CALLTYPE>`


## Physical Channels
### Analog
* Smart to have a narrow and wide channel available.
* CPS won't let you set appropriate amateur frequencies in this UI.
### Digital
* Color Code needs to match other radios; 0, 1 are common values for simplex contacts.
* Unless you specifically need Dual Capacity Direct Mode, leave it disabled. Repeater/Time Slot doesn't matter (either value works, I've tested this).
* CPS won't let you set appropriate amateur frequencies in this UI.
* Contact Name needs set to the talkgroup you want to use (again, probably 99).
* RX Group List can remain None, as this will still receive the talkgroup that was configured for transmitting

### Settings that only show up in View->Expert mode
* Option Board: should be disabled!
* Admit Criteria: should be Always!

CPS16: (Radio)->Channels->(Zone)

![CPS16 screenshot 1 of Zone1](screenshots/channels_cps-basic-1.png)

![CPS16 screenshot 2 of Zone1](screenshots/channels_cps-basic-2.png)

XML: `<LTD_CODEPLUG>` -> `<APP_PARTITION>` -> `<CNV_PER_CMP_TYPE_GRP>` -> `<CNV_PER_CMP_TYPE>`

## Amateur Frequencies
CPS16 won't let you set appropriate values in the UI, but if you create a codeplug file with the frequencies already adjusted, you can open it and write it to the radio without CPS complaining/changing them.
**Make sure you save the file**, as CPS16 will correct the frequencies when reading it back.

1. Decode the codeplug file we've built so far

`python codeplug.py decode -c ./codeplug.cfg -o ./codeplug.xml ./codeplug-unmodified.ctb`

2. Edit the RX band edges (on my radios, TX didn't need modified to include the amateur segment):

`<LTD_CODEPLUG>` -> `<SECURITY_PARTITION>` -> `<RADIO_SECURITY_INFO_CMP_TYPE_GRP>` -> `<RADIO_SECURITY_INFO_CMP_TYPE>`

```
        <RS_BANDMINFREQ2 Applicable="Enabled" ListID="0">902.000000</RS_BANDMINFREQ2>
...
        <RS_MULTIRXFREQRGN Applicable="Enabled" ListID="0">851.000000-870.000000
902.000000-941.000000</RS_MULTIRXFREQRGN>
```

3. For each channel, adjust the TX and RX frequency:
`<LTD_CODEPLUG>` -> `<APP_PARTITION>` -> `<CNV_PER_CMP_TYPE_GRP>` -> `<CNV_PER_CMP_TYPE>`

```
        <CP_TXFREQ Applicable="Enabled" ListID="0">927.100000</CP_TXFREQ>
        <CP_RXFREQ Applicable="Enabled" ListID="0">927.100000</CP_RXFREQ>
```

4. Re-encode the codeplug file
`python codeplug.py build -c ./codeplug.cfg -o ./codeplug-modified.ctb ./codeplug.xml`

5. Open the modified codeplug file in CPS16 and write to your radio.
