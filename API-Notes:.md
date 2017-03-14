Make sure you have vr-version in your Accept Header(application/*+xml;version=6.0;vr-version=3.0)
 
Otherwise it uses an old version of the API and doesn’t return some of the date.  I forgot about this, and was just banging my head for 15 minutes.
 
**GET the replications per org:** /api/org/{UUID}/replications

Example Return:

`<Reference href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-93190632-887d-47f6-ac77-95201edaa7ab" id="urn:hcs:replication:30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-93190632-887d-47f6-ac77-95201edaa7ab" type="application/vnd.vmware.hcs.replicationGroup+xml"/>`
`<Reference href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" id="urn:hcs:replication:30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" type="application/vnd.vmware.hcs.replicationGroup+xml"/>`
 
**GET each replication:** /api/vr/replications/{BIG_UUID}

Example Return:

`<ns2:ReplicationGroup xmlns="http://www.vmware.com/vcloud/v1.5" xmlns:ns2="http://www.vmware.com/vr/v6.0" xmlns:ns3="http://schemas.dmtf.org/ovf/envelope/1" xmlns:ns4="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_VirtualSystemSettingData" xmlns:ns5="http://schemas.dmtf.org/wbem/wscim/1/common" xmlns:ns6="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_ResourceAllocationSettingData" xmlns:ns7="http://schemas.dmtf.org/ovf/environment/1" xmlns:ns8="http://www.vmware.com/vcloud/extension/v1.5" xmlns:ns9="http://www.vmware.com/vr/v6.0/internal" xmlns:ns10="http://www.vmware.com/vcloud/versions" xmlns:ns11="http://www.vmware.com/vcloud/vcta" name="TestVM" id="urn:hcs:replication:30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" type="application/vnd.vmware.hcs.replicationGroup+xml">`
    `<Link rel="operation:plannedMigration" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/action/plannedMigration" type="application/vnd.vmware.hcs.failoverParams+xml"/>`
    `<Link rel="operation:failover" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/action/failover" type="application/vnd.vmware.hcs.failoverParams+xml"/>`
    `<Link rel="operation:testCleanup" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/action/testCleanup"/>`
    `<Link rel="operation:switchVrServer" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/action/switchVrServer"/>`
    `<Link rel="down:details" href="https://10.162.102.164/api/admin/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/details" type="application/vnd.vmware.hcs.adminReplicationGroupDetails+xml"/>`
    `<Link rel="operation:moveReplication" href="https://10.162.102.164/api/admin/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/action/moveReplication" type="application/vnd.vmware.hcs.adminMoveReplicationGroupParams+xml"/>`
    `<Link rel="down:instances" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/instances" type="application/vnd.vmware.hcs.replicationGroupInstanceList+xml"/>`
    `<Link rel="operation:setVmConfig" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/action/setVmConfiguration" type="application/vnd.vmware.hcs.setVmConfigurationParams+xml"/>`
    `<Link rel="remove" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" id="30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" type="application/vnd.vmware.hcs.replicationGroup+xml"/>`
    `<Link rel="up" href="https://10.162.102.164/api/vr/peers/30c11cd7-98ad-42b4-8595-7f0c672cddbd--9b055fcf-7cb5-4422-8f61-a7f01d433810" type="application/vnd.vmware.hcs.peer+xml"/>`
    `<ns2:Rpo>240</ns2:Rpo>`
    `<ns2:QuiesceGuestEnabled>false</ns2:QuiesceGuestEnabled>`
    `<ns2:NetworkCompressionEnabled>false</ns2:NetworkCompressionEnabled>`
    `<ns2:PlaceholderVappId>urn:vcloud:vapp:3f90dfdd-57df-44fd-aac4-6160a529aab4</ns2:PlaceholderVappId>`
    `<ns2:EventPartitionId>940b3d5d-a3e4-4d4d-b458-008f585462e5</ns2:EventPartitionId>`
    `<ns2:ReplicationState>OK</ns2:ReplicationState>`
    `<ns2:VrServerInfo>`
        `<ns2:Uuid>52e37023-214b-ae07-1441-3bf110f6c497</ns2:Uuid>`
    `</ns2:VrServerInfo>`
    `<ns2:NextInstanceSequenceNumber>394</ns2:NextInstanceSequenceNumber>`
    `<ns2:Paused>false</ns2:Paused>`
    `<ns2:CurrentRpoViolation>0</ns2:CurrentRpoViolation>`
    `<ns2:TestRecoveryState>complete</ns2:TestRecoveryState>`
    `<ns2:TestRecoveryCompletionTime>2017-03-03T12:04:31.082Z</ns2:TestRecoveryCompletionTime>`
    `<ns2:RecoveryState>notStarted</ns2:RecoveryState>`
    `<ns2:ReplicationGroupInstance>`
        `<ns2:TransferStartTime>2017-03-14T19:47:24.000Z</ns2:TransferStartTime>`
        `<ns2:TransferSeconds>1</ns2:TransferSeconds>`
        `<ns2:TransferBytes>0</ns2:TransferBytes>`
    `</ns2:ReplicationGroupInstance>`
`</ns2:ReplicationGroup>`
 
 
One of the things returned is:

   `<ns2:ReplicationGroupInstance>`
        `<ns2:TransferStartTime>2017-03-14T19:47:24.000Z</ns2:TransferStartTime>`
        `<ns2:TransferSeconds>1</ns2:TransferSeconds>`
        `<ns2:TransferBytes>0</ns2:TransferBytes>`
    `</ns2:ReplicationGroupInstance>`

This is the last successful sync.  You have when it started, how long it took, and how much was transferred.
 
If you want all the transfer data, there is a link to “instances” returned:
`<Link rel="down:details" href="https://10.162.102.164/api/admin/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/details" type="application/vnd.vmware.hcs.adminReplicationGroupDetails+xml"/>`

This gives you all replication instances, or each instance of transfer data.  You can sum those based on Date.

Example Return:

`<ns2:ReplicationGroupInstanceList xmlns="http://www.vmware.com/vcloud/v1.5" xmlns:ns2="http://www.vmware.com/vr/v6.0" xmlns:ns3="http://schemas.dmtf.org/ovf/envelope/1" xmlns:ns4="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_VirtualSystemSettingData" xmlns:ns5="http://schemas.dmtf.org/wbem/wscim/1/common" xmlns:ns6="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_ResourceAllocationSettingData" xmlns:ns7="http://schemas.dmtf.org/ovf/environment/1" xmlns:ns8="http://www.vmware.com/vcloud/extension/v1.5" xmlns:ns9="http://www.vmware.com/vr/v6.0/internal" xmlns:ns10="http://www.vmware.com/vcloud/versions" xmlns:ns11="http://www.vmware.com/vcloud/vcta" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/instances">`
    `<Link rel="up" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" type="application/vnd.vmware.hcs.replicationGroup+xml"/>`
    `<ns2:ReplicaSpaceRequirements>103817216</ns2:ReplicaSpaceRequirements>`
    `<ns2:Instance>`
        `<ns2:Id>GINST-Hbr.Replica.GroupInstance.0000000000000189/CGID-dc0d4a89-9050-4181-a352-c85878831a7b</ns2:Id>`
        `<ns2:TransferStartTime>2017-03-14T19:47:24.000Z</ns2:TransferStartTime>`
        `<ns2:TransferSeconds>1</ns2:TransferSeconds>`
        `<ns2:TransferBytes>0</ns2:TransferBytes>`
    `</ns2:Instance>`
    `<ns2:Instance>`
        `<ns2:Id>GINST-Hbr.Replica.GroupInstance.0000000000000143/CGID-dc0d4a89-9050-4181-a352-c85878831a7b</ns2:Id>`
        `<ns2:TransferStartTime>2017-03-03T10:28:11.000Z</ns2:TransferStartTime>`
        `<ns2:TransferSeconds>1</ns2:TransferSeconds>`
        `<ns2:TransferBytes>0</ns2:TransferBytes>`
    `</ns2:Instance>`
`</ns2:ReplicationGroupInstanceList>`
 
If you want all the disk data, there is a link to “details” returned:

`<Link rel="down:details" href="https://10.162.102.164/api/admin/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/details" type="application/vnd.vmware.hcs.adminReplicationGroupDetails+xml"/>`

This gives you all disk information associated with the VM.

Example Return:

`<ns2:ReplicationGroupDetails xmlns="http://www.vmware.com/vcloud/v1.5" xmlns:ns2="http://www.vmware.com/vr/v6.0" xmlns:ns3="http://schemas.dmtf.org/ovf/envelope/1" xmlns:ns4="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_VirtualSystemSettingData" xmlns:ns5="http://schemas.dmtf.org/wbem/wscim/1/common" xmlns:ns6="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_ResourceAllocationSettingData" xmlns:ns7="http://schemas.dmtf.org/ovf/environment/1" xmlns:ns8="http://www.vmware.com/vcloud/extension/v1.5" xmlns:ns9="http://www.vmware.com/vr/v6.0/internal" xmlns:ns10="http://www.vmware.com/vcloud/versions" xmlns:ns11="http://www.vmware.com/vcloud/vcta" href="https://10.162.102.164/api/admin/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b/details">`
    `<Link rel="up" href="https://10.162.102.164/api/vr/replications/30c11cd7-98ad-42b4-8595-7f0c672cddbd--CGID-dc0d4a89-9050-4181-a352-c85878831a7b" type="application/vnd.vmware.hcs.replicationGroup+xml"/>`
    `<Link rel="up" href="https://10.162.102.164/api/vApp/vapp-3f90dfdd-57df-44fd-aac4-6160a529aab4" type="application/vnd.vmware.vcloud.vApp+xml"/>`
    `<ns2:Vm>`
        `<ns2:VmVimObjectRef>`
            `<ns8:VimServerRef href="https://10.162.102.164/api/admin/extension/vimServer/38a07776-b81a-4e20-985d-671f2aa44caf" id="urn:vcloud:vimserver:38a07776-b81a-4e20-985d-671f2aa44caf" type="application/vnd.vmware.admin.vmwvirtualcenter"/>`
            `<ns8:MoRef>vm-76</ns8:MoRef>`
            `<ns8:VimObjectType>VIRTUAL_MACHINE</ns8:VimObjectType>`
        `</ns2:VmVimObjectRef>`
        `<ns2:Disk>`
            `<ns2:Uuid>CFGFILES-DISK-ID</ns2:Uuid>`
            `<ns2:DatastoreVimObjectRef>`
                `<ns8:VimServerRef href="https://10.162.102.164/api/admin/extension/vimServer/38a07776-b81a-4e20-985d-671f2aa44caf" id="urn:vcloud:vimserver:38a07776-b81a-4e20-985d-671f2aa44caf" type="application/vnd.vmware.admin.vmwvirtualcenter"/>`
                `<ns8:MoRef>datastore-23</ns8:MoRef>`
                `<ns8:VimObjectType>DATASTORE</ns8:VimObjectType>`
            `</ns2:DatastoreVimObjectRef>`
            `<ns2:DeviceKey>-1</ns2:DeviceKey>`
            `<ns2:SpaceRequirement>10485760</ns2:SpaceRequirement>`
        `</ns2:Disk>`
        `<ns2:Disk>`
            `<ns2:Uuid>6000C29d-86e0-56e5-c4f6-2c1db4a05b68</ns2:Uuid>`
            `<ns2:DatastoreVimObjectRef>`
                `<ns8:VimServerRef href="https://10.162.102.164/api/admin/extension/vimServer/38a07776-b81a-4e20-985d-671f2aa44caf" id="urn:vcloud:vimserver:38a07776-b81a-4e20-985d-671f2aa44caf" type="application/vnd.vmware.admin.vmwvirtualcenter"/>`
                `<ns8:MoRef>datastore-23</ns8:MoRef>`
                `<ns8:VimObjectType>DATASTORE</ns8:VimObjectType>`
            `</ns2:DatastoreVimObjectRef>`
            `<ns2:DeviceKey>3003</ns2:DeviceKey>`
            `<ns2:SpaceRequirement>93331456</ns2:SpaceRequirement>`
        `</ns2:Disk>`
        `<ns2:VmReplicationTag>CGID-f72e9476-c5db-4cc8-8e29-0f429a3ae642</ns2:VmReplicationTag>`
    `</ns2:Vm>`
 
You will notice that the above call returns a disk of “<ns2:DeviceKey>-1</ns2:DeviceKey>”, this is the VM Configuration Files. If you want to charge someone for total VM size, not just Disk size, add this in as well.  The other Disks represent each disk on the VM. If the user has configured Multi-Point In Time recovery, these numbers will account for that.
