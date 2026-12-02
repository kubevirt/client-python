# V1CPU

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cores** | **int** | Cores specifies the number of cores inside the vmi. Defaults to 1 if omitted or set to 0. | [optional] 
**dedicated_cpu_placement** | **bool** | DedicatedCPUPlacement requests the scheduler to place the VirtualMachineInstance on a node with enough dedicated pCPUs and pin the vCPUs to it. | [optional] 
**features** | [**list[V1CPUFeature]**](V1CPUFeature.md) | Features specifies the CPU features list inside the VMI. | [optional] 
**isolate_emulator_thread** | **bool** | IsolateEmulatorThread requests one more dedicated pCPU to be allocated for the VMI to place the emulator thread on it. | [optional] 
**max_sockets** | **int** | MaxSockets specifies the maximum amount of sockets that can be hotplugged | [optional] 
**model** | **str** | Model specifies the CPU model inside the VMI. List of available models https://github.com/libvirt/libvirt/tree/master/src/cpu_map. It is possible to specify special cases like \&quot;host-passthrough\&quot; to get the same CPU as the node and \&quot;host-model\&quot; to get CPU closest to the node one. Defaults to host-model. | [optional] 
**numa** | [**V1NUMA**](V1NUMA.md) | NUMA allows specifying settings for the guest NUMA topology | [optional] 
**realtime** | [**V1Realtime**](V1Realtime.md) | Realtime instructs the virt-launcher to tune the VMI for lower latency, optional for real time workloads | [optional] 
**sockets** | **int** | Sockets specifies the number of sockets inside the vmi. Defaults to 1 if omitted or set to 0. If cores, sockets and threads are all omitted or set to 0, sockets defaults to the CPU limit, if specified, or the CPU request, rounded up to the nearest integer. | [optional] 
**threads** | **int** | Threads specifies the number of threads inside the vmi. Defaults to 1 if omitted or set to 0. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


