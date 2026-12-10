# V1beta1VirtualMachineBackupSpec

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**force_full_backup** | **bool** | ForceFullBackup indicates that a full backup is desired | [optional] 
**mode** | **str** | Mode specifies the way the backup output will be received. Deleting an in-progress backup aborts it. A Pull backup deleted before its TTL expires is marked Complete; any other aborted backup is marked Failed. | [optional] 
**pvc_name** | **str** | PvcName required in push mode. Specifies the name of the PVC where the backup output will be stored | [optional] 
**skip_quiesce** | **bool** | SkipQuiesce indicates whether the VM&#39;s filesystem shoule not be quiesced before the backup | [optional] 
**source** | [**IoK8sApiCoreV1TypedLocalObjectReference**](IoK8sApiCoreV1TypedLocalObjectReference.md) | Source specifies the backup source - either a VirtualMachine or a VirtualMachineBackupTracker. When Kind is VirtualMachine: performs a backup of the specified VM. When Kind is VirtualMachineBackupTracker: uses the tracker to get the source VM and the base checkpoint for incremental backup. The tracker will be updated with the new checkpoint after backup completion. | 
**token_secret_ref** | **str** | TokenSecretRef is the name of the secret that will be used to pull the backup from an associated endpoint | [optional] 
**ttl_duration** | [**IoK8sApimachineryPkgApisMetaV1Duration**](IoK8sApimachineryPkgApisMetaV1Duration.md) | TTLDuration limits the lifetime of a pull mode backup and its export, counting from CreationTimestamp. An in-progress backup that outlives it is aborted and marked Failed. When omitted, a reasonable default is applied. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


