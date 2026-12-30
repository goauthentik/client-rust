# ScimResourceTypeDiscovery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**models::ScimResourceTypeDiscoveryStatusEnum**](SCIMResourceTypeDiscoveryStatusEnum.md) |  | [readonly]
**resource_types** | [**Vec<models::ScimResourceType>**](SCIMResourceType.md) |  | [readonly]
**fetched_at** | **chrono::DateTime<chrono::FixedOffset>** | Time the discovery attempt completed, including failed attempts. | [readonly]
**cached** | **bool** |  | [readonly]
**detail** | **String** |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


