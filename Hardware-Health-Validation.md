

    import pywbem


    ecom_url = "https://10.5.36.50:5989"
    ecom = pywbem.WBEMConnection(ecom_url,("admin","#1Password"), default_namespace="root/emc")


    # Gather a list
    ecom.EnumerateInstanceNames("EMC_StorageSystem")




    [CIMInstanceName(classname=u'Clar_StorageSystem', keybindings=NocaseDict({u'CreationClassName': u'Clar_StorageSystem', u'Name': u'CLARiiON+APM00043304165'}), namespace='root/emc'),
     CIMInstanceName(classname=u'Clar_StorageSystem', keybindings=NocaseDict({u'CreationClassName': u'Clar_StorageSystem', u'Name': u'CLARiiON+APM00111903059'}), namespace='root/emc')]




    # Locate our specific array instance
    #array_serial = "APM00111903059"
    array_serial = "APM00043304165"
    
    for storage in ecom.EnumerateInstanceNames("EMC_StorageSystem"):
        if array_serial in storage['Name']:
            vnx = storage

Enumeration of Disk Drives
==============

### MOF (EMC_DiskDrive)


    print ecom.GetClass("EMC_DiskDrive").tomof()

       [EMC_Base (True),
        Version ("2.8.0")]
    class EMC_DiskDrive : SNIA_DiskDrive {
    
          [Description ("Total number of usable blocks, of size DefaultBlockSize.")]
       uint64 EMCNumberOfBlocks;
    
          [Description ("Disk manufacturer.")]
       string EMCManufacturer;
    
          [Override ("EnabledDefault"),
           Write (False)]
       uint16 EnabledDefault;
    
          [Override ("OperationalStatus"),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "..", "0x8000", "0x8001", "0x8002", "0x8003", "0x8004", "0x8005", "0x8006", "0x8007", "0x8008", "0x8009", "0x800a.."},
           Values {"Unknown", "Other", "OK", "Degraded", "Stressed", "Predictive Failure", "Error", "Non-Recoverable Error", "Starting", "Stopping", "Stopped", "In Service", "No Contact", "Lost Communication", "Aborted", "Dormant", "Supporting Entity in Error", "Completed", "Power Mode", "Relocating", "DMTF Reserved", "Removed", "Online", "Offline", "Rebooting", "Success", "Failure", "Write Disabled", "Write Protected", "Not Ready", "Power Saving Mode", "Vendor Reserved"}]
       uint16 OperationalStatus;
    
          [Description ("Actual number of blocks on the disk.")]
       uint64 EMCActualBlocks;
    
          [Description ("If true, the disk drive in use by a volume, \""copy services, or a "
           "system reserved device/service.")]
       boolean EMCInUse;
    
          [Description ("Indicates the \"location\" of the object. \n\""\'Internal\' - The "
           "object exists in the \""containing system. \n\""\'External\' - The "
           "object exists outside of \""the containing system. \n\""\'Imported\' - "
           "The object exists outside of \""the containing system, however, the "
           "system \""has access to the data of the object."),
           ValueMap {"0", "2", "3", "4", "..", "32767..65534"},
           Values {"Unknown", "Internal", "External", "Imported", "DMTF Reserved", "Vendor Reserved"}]
       uint16 EMCLocality;
    
          [Description ("Disk revolutions per minute.")]
       uint32 EMCRevolutionsPerMinute;
    
          [Description ("The disk name as it is known at the API level.\""The format usually "
           "is: <director_id>:<interface><scsi_id>")]
       string EMCDiskName;
    
          [Description ("Gives the Disk Group number that this disk belongs to")]
       uint32 EMCDiskGroupNumber;
    
          [Description ("Disk serial number.")]
       string EMCSerialNumber;
    
          [Description ("Total number of free blocks.")]
       uint64 EMCFreeBlocks;
    
          [Description ("Set to true if this disk drive is designated as \""a vault disk. Some "
           "amount of capacity of the \""disk drive is reserved for storing the "
           "storage \""system cache.")]
       boolean EMCIsVault;
    };
    
    


    drives = ecom.Associators(vnx,ResultClass="EMC_DiskDrive")
    for i in drives:
        zabbix_key = "emc.vnx.health.Status[%s]" % (i["SystemName"] + "+" + i["Name"])
        print " ".join([array_serial,zabbix_key,"TimeStamp"," ".join(i["StatusDescriptions"])])
        

    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_9] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_10] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_11] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_12] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_13] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0_14] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_9] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_10] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_11] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_12] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_13] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1_14] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_9] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_10] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_11] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_12] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_13] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2_14] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1_14] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_0] TimeStamp Removed
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_2] TimeStamp Removed
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2_9] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_9] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_10] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_11] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_12] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_13] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3_14] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_0] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_1] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_2] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_3] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_4] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_5] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_6] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_7] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_8] TimeStamp OK
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4_14] TimeStamp OK
    

# Enumeration of LCC Cards

### MOF (EMC_LinkControlDevice)



    print ecom.GetClass("EMC_LinkControlDevice").tomof()

       [Description ("logical device paralleling physical EMC_LinkControlCard"),
        EMC_CompatibleCIMVersions {"2.9.0", "2.9.1", "2.10.0"},
        EMC_Version ("0.1.0")]
    class EMC_LinkControlDevice : EMC_PassThroughModule {
    
          [Override ("OperationalStatus"),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "..", "0x8000", "0x8001", "0x8002", "0x8003", "0x8004", "0x8005", "0x8006", "0x8007", "0x8008", "0x8009.."},
           Values {"Unknown", "Other", "OK", "Degraded", "Stressed", "Predictive Failure", "Error", "Non-Recoverable Error", "Starting", "Stopping", "Stopped", "In Service", "No Contact", "Lost Communication", "Aborted", "Dormant", "Supporting Entity in Error", "Completed", "Power Mode", "Relocating", "DMTF Reserved", "Removed", "Online", "Offline", "Rebooting", "Success", "Failure", "Write Disabled", "Write Protected", "Not Ready", "Vendor Reserved"}]
       uint16 OperationalStatus;
    
          [Description ("EMC card ID for this card."),
           Experimental (True)]
       string EMCCardID;
    
          [Description ("Type of this Link control card. Beginning with the Voyager enclosures "
           "on Clariion, we \""have a new type of LCC called the ICM, and so this "
           "property is used to surface the different types."),
           ValueMap {"0", "1", "2"},
           Values {"Not Available", "Edge Expander LCC", "Interconnect Module LCC"}]
       uint16 EMCLCCType;
    };
    
    


    lcc_cards = ecom.Associators(vnx,ResultClass = "EMC_LinkControlDevice")
    for card in lcc_cards:
        zabbix_key = "emc.vnx.health.Status[%s]" % card["DeviceID"]
        print " ".join([array_serial,zabbix_key,"TimeStamp"," ".join(card["StatusDescriptions"])])

    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1++EE+B] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2++EE+A] TimeStamp OK ONLINE
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2++EE+B] TimeStamp OK ONLINE
    

Enclosure Enumeration 
============================================

### MOF (EMC_EnclosureChassis)


    print ecom.GetClass("EMC_EnclosureChassis").tomof()

       [Description ("subchassis containing physical elements such as storage \""processors, "
        "disks"),
        EMC_CompatibleCIMVersions {"2.8.0", "2.9.0", "2.9.1", "2.10.0"},
        EMC_Version ("0.1.0")]
    class EMC_EnclosureChassis : EMC_Chassis {
    
          [Description ("Describes the status of input power reporting, applicable to Clariion "
           "CX5 arrays."),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7"},
           Values {"Not Available", "Other", "Invalid", "Valid", "Unsupported", "Uninitialized", "Sample not available", "Sample size too small"}]
       uint16 EMCInputPowerStatus;
    
          [Description ("Defines the number of disk slots in each bank in the enclosure.\""This "
           "is value is only applicable to Clariion Voyager enclosures,\""where "
           "the disk numbering follows the Bank-Slot notation.")]
       uint32 EMCDiskSlotsPerBank;
    
          [Description ("Defines the current input power of the enclosure in watts, if the "
           "reporting status is valid.")]
       uint32 EMCCurrentInputPower;
    
          [Description ("Defines the average air inlet temperature of the enclosure in degree "
           "celsius, if the reporting status is valid.")]
       uint32 EMCAverageAirInletTemperature;
    
          [Description ("Defines the usage restriction of this enclosure."),
           ValueMap {"0", "1", "2", "3", "4", "5", "6"},
           Values {"Unknown", "Disk", "Processor", "System", "Dreadnought", "MatrixInterfaceBoard", "Drive"}]
       uint16 EMCUsageRestriction;
    
          [Description ("Describes the status of temperature reporting, applicable to Clariion "
           "CX5 arrays."),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7"},
           Values {"Not Available", "Other", "Invalid", "Valid", "Unsupported", "Uninitialized", "Sample not available", "Sample size too small"}]
       uint16 EMCAirInletTemperatureStatus;
    
          [Description ("Defines the average input power of the enclosure in watts, if the "
           "reporting status is valid.")]
       uint32 EMCAverageInputPower;
    
          [Description ("Defines the current air inlet temperature of the enclosure in degree "
           "celsius, if the reporting status is valid.")]
       uint32 EMCCurrentAirInletTemperature;
    };
    
    


    # To get our enclosures, we need to look at the ArrayChassis
    array_chassis = ecom.AssociatorNames(vnx,ResultClass="EMC_ArrayChassis")[0]
    enclosures = ecom.Associators(array_chassis,ResultClass="EMC_EnclosureChassis")
    
    convert_to_f = lambda x: (1.8 * x) + 32
    
    for enclosure in enclosures:
        # Status
        zabbix_key = "emc.vnx.health.Status[%s]" % enclosure["Tag"]
        zabbix_value = " ".join(enclosure["StatusDescriptions"])
        print " ".join([array_serial,zabbix_key,"TimeStamp",'"%s"' % zabbix_value])
        
        # Power and Temperature
        # TODO: Validate we got good values
        zabbix_key = "emc.vnx.health.EMCCurrentInputPower[%s]" % enclosure["Tag"]
        print " ".join([array_serial,zabbix_key,"TimeStamp",str(enclosure["EMCCurrentInputPower"])])
        zabbix_key = "emc.vnx.health.EMCCurrentAirInletTemperature[%s]" % enclosure["Tag"]
        print " ".join([array_serial,zabbix_key,"TimeStamp",str(convert_to_f(int(enclosure["EMCCurrentAirInletTemperature"])))])

    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A+] TimeStamp "Degraded ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+SPE5_N/A_N/A+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+SPE5_N/A_N/A+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_3+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+1_3+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+1_3+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_0+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+0_0+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+0_0+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_4+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+1_4+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+1_4+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_1+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+0_1+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+0_1+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+0_2+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+0_2+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+0_2+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_0+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+1_0+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+1_0+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_1+] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+1_1+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+1_1+] TimeStamp 32.0
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+1_2+] TimeStamp "Degraded ONLINE"
    APM00043304165 emc.vnx.health.EMCCurrentInputPower[CLARiiON+APM00043304165+1_2+] TimeStamp 0
    APM00043304165 emc.vnx.health.EMCCurrentAirInletTemperature[CLARiiON+APM00043304165+1_2+] TimeStamp 32.0
    

Power Supplies
========
### MOF (EMC_PowerDevice)


    print ecom.GetClass("EMC_PowerDevice").tomof()

       [Description ("logical device paralleling physical EMC_PowerModule"),
        EMC_CompatibleCIMVersions {"2.9.0", "2.9.1", "2.10.0"},
        EMC_Version ("0.1.0")]
    class EMC_PowerDevice : EMC_PowerSupply {
    
          [Description ("EMC power ID for this power supply device."),
           Experimental (True)]
       string EMCPowerSupplyID;
    
          [Override ("OperationalStatus"),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "..", "0x8000", "0x8001", "0x8002", "0x8003", "0x8004", "0x8005", "0x8006", "0x8007", "0x8008", "0x8009.."},
           Values {"Unknown", "Other", "OK", "Degraded", "Stressed", "Predictive Failure", "Error", "Non-Recoverable Error", "Starting", "Stopping", "Stopped", "In Service", "No Contact", "Lost Communication", "Aborted", "Dormant", "Supporting Entity in Error", "Completed", "Power Mode", "Relocating", "DMTF Reserved", "Removed", "Online", "Offline", "Rebooting", "Success", "Failure", "Write Disabled", "Write Protected", "Not Ready", "Vendor Reserved"}]
       uint16 OperationalStatus;
    };
    
    


    power_supplies = ecom.Associators(vnx,ResultClass="EMC_PowerDevice")


    for power_dev in power_supplies:
        zabbix_key = "enc.vnx.health.Status[%s]" % power_dev["DeviceID"]
        zabbix_value = " ".join(power_dev["StatusDescriptions"])
        print " ".join([array_serial,zabbix_key,"TimeStamp",'"%s"' % zabbix_value])

    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A++A0] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A++A1] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A++B0] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A++B1] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_3++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_3++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+0_0++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+0_0++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_4++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_4++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+0_1++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+0_1++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+0_2++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+0_2++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_0++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_0++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_1++A] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_1++B] TimeStamp "OK ONLINE"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_2++A] TimeStamp "Error FAILURE NOT_READY"
    APM00043304165 enc.vnx.health.Status[CLARiiON+APM00043304165+1_2++B] TimeStamp "OK ONLINE"
    

### MOF (EMC_BatteryDevice)


    print ecom.GetClass("EMC_BatteryDevice").tomof()

       [Description ("logical device paralleling physical EMC_BatteryModule"),
        EMC_CompatibleCIMVersions {"2.9.0", "2.9.1", "2.10.0"},
        EMC_Version ("0.1.0")]
    class EMC_BatteryDevice : EMC_Battery {
    
          [Override ("EnabledDefault"),
           Write (False)]
       uint16 EnabledDefault;
    
          [Override ("OperationalStatus"),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "..", "0x8000", "0x8001", "0x8002", "0x8003", "0x8004", "0x8005", "0x8006", "0x8007", "0x8008", "0x8009.."},
           Values {"Unknown", "Other", "OK", "Degraded", "Stressed", "Predictive Failure", "Error", "Non-Recoverable Error", "Starting", "Stopping", "Stopped", "In Service", "No Contact", "Lost Communication", "Aborted", "Dormant", "Supporting Entity in Error", "Completed", "Power Mode", "Relocating", "DMTF Reserved", "Removed", "Online", "Offline", "Rebooting", "Success", "Failure", "Write Disabled", "Write Protected", "Not Ready", "Vendor Reserved"}]
       uint16 OperationalStatus;
    
          [Description ("EMC battery ID for this battery device."),
           Experimental (True)]
       string EMCBatteryID;
    };
    
    


    batteries = ecom.Associators(vnx,ResultClass="EMC_BatteryDevice")
    for battery in batteries:
        zabbix_key = "emc.vnx.health.Status[%s]" % battery["DeviceID"]
        print " ".join([array_serial,zabbix_key,"TimeStamp"," ".join(battery["StatusDescriptions"])])  

    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A+A] TimeStamp Error FAILURE NOT_READY
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+SPE5_N/A_N/A+B] TimeStamp Error FAILURE NOT_READY
    

Storage Processors
==========
### MOF (EMC_StorageProcessorSystem)


    storage_procs = ecom.Associators(vnx,ResultClass="EMC_StorageProcessorSystem")


    for sp in storage_procs:
        zabbix_key = "emc.vnx.health.Status[%s]" % sp["Name"]
        zabbix_value = " ".join(sp["StatusDescriptions"])
        print " ".join([array_serial,zabbix_key,"TimeStamp",'"%s"' % zabbix_value])

    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+SP_A] TimeStamp "OK ONLINE"
    APM00043304165 emc.vnx.health.Status[CLARiiON+APM00043304165+SP_B] TimeStamp "OK ONLINE"
    

FANs
====
### MOF (EMC_FanDevice)


    print ecom.GetClass("EMC_FanDevice").tomof()

       [Description ("logical device paralleling physical EMC_FanModule"),
        EMC_CompatibleCIMVersions {"2.9.0", "2.9.1", "2.10.0"},
        EMC_Version ("0.1.0")]
    class EMC_FanDevice : EMC_Fan {
    
          [Override ("OperationalStatus"),
           ValueMap {"0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11", "12", "13", "14", "15", "16", "17", "18", "19", "..", "0x8000", "0x8001", "0x8002", "0x8003", "0x8004", "0x8005", "0x8006", "0x8007", "0x8008", "0x8009.."},
           Values {"Unknown", "Other", "OK", "Degraded", "Stressed", "Predictive Failure", "Error", "Non-Recoverable Error", "Starting", "Stopping", "Stopped", "In Service", "No Contact", "Lost Communication", "Aborted", "Dormant", "Supporting Entity in Error", "Completed", "Power Mode", "Relocating", "DMTF Reserved", "Removed", "Online", "Offline", "Rebooting", "Success", "Failure", "Write Disabled", "Write Protected", "Not Ready", "Vendor Reserved"}]
       uint16 OperationalStatus;
    
          [Description ("EMC fan ID for this fan device."),
           Experimental (True)]
       string EMCFanID;
    };
    
    


    fans = ecom.Associators(vnx,ResultClass="EMC_FanDevice")
    for fan in fans:
        print fan["DeviceID"]
        print fan["StatusDescriptions"]

    CLARiiON+APM00043304165+1_3++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_3++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+0_0++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+0_0++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_4++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_4++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+0_1++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+0_1++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+0_2++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+0_2++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_0++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_0++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_1++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_1++B
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_2++A
    [u'OK', u'ONLINE']
    CLARiiON+APM00043304165+1_2++B
    [u'OK', u'ONLINE']
    


    


    
