# PatchedOAuth2ProviderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | Option<**String**> |  | [optional]
**authentication_flow** | Option<**uuid::Uuid**> | Flow used for authentication when the associated application is accessed by an un-authenticated user. | [optional]
**authorization_flow** | Option<**uuid::Uuid**> | Flow used when authorizing this provider. | [optional]
**invalidation_flow** | Option<**uuid::Uuid**> | Flow used ending the session from a provider. | [optional]
**property_mappings** | Option<**Vec<uuid::Uuid>**> |  | [optional]
**client_type** | Option<[**models::ClientTypeEnum**](ClientTypeEnum.md)> | Confidential clients are capable of maintaining the confidentiality of their credentials. Public clients are incapable | [optional]
**grant_types** | Option<[**Vec<models::GrantTypeEnum>**](GrantTypeEnum.md)> |  | [optional]
**client_id** | Option<**String**> |  | [optional]
**client_secret** | Option<**String**> |  | [optional]
**access_code_validity** | Option<**String**> | Access codes not valid on or after current time + this value (Format: hours=1;minutes=2;seconds=3). | [optional]
**access_token_validity** | Option<**String**> | Tokens not valid on or after current time + this value (Format: hours=1;minutes=2;seconds=3). | [optional]
**refresh_token_validity** | Option<**String**> | Tokens not valid on or after current time + this value (Format: hours=1;minutes=2;seconds=3). | [optional]
**refresh_token_threshold** | Option<**String**> | When refreshing a token, if the refresh token is valid for less than this duration, it will be renewed. When set to seconds=0, token will always be renewed. (Format: hours=1;minutes=2;seconds=3). | [optional]
**refresh_token_revoke_family_on_reuse** | Option<**bool**> | When a refresh token which has already been rotated is used again, revoke all refresh and access tokens issued from the same authorization. Reuse indicates that the token may have been stolen. | [optional]
**refresh_token_reuse_grace_period** | Option<**String**> | Allow the most recently rotated refresh token to be used again for this duration without revoking its family, for clients which retry or send concurrent refresh requests. Only applies when revoking the family on reuse is enabled. (Format: hours=1;minutes=2;seconds=3). | [optional]
**include_claims_in_id_token** | Option<**bool**> | Include User claims from scopes in the id_token, for applications that don't access the userinfo endpoint. | [optional]
**signing_key** | Option<**uuid::Uuid**> | Key used to sign the tokens. | [optional]
**encryption_key** | Option<**uuid::Uuid**> | Key used to encrypt the tokens. When set, tokens will be encrypted and returned as JWEs. | [optional]
**redirect_uris** | Option<[**Vec<models::RedirectUriRequest>**](RedirectURIRequest.md)> |  | [optional]
**logout_uri** | Option<**String**> |  | [optional]
**logout_method** | Option<[**models::OAuth2ProviderLogoutMethodEnum**](OAuth2ProviderLogoutMethodEnum.md)> | Backchannel logs out with server to server calls. Frontchannel uses iframes in your browser | [optional]
**sub_mode** | Option<[**models::SubModeEnum**](SubModeEnum.md)> | Configure what data should be used as unique User Identifier. For most cases, the default should be fine. | [optional]
**issuer_mode** | Option<[**models::IssuerModeEnum**](IssuerModeEnum.md)> | Configure how the issuer field of the ID Token should be filled. | [optional]
**jwt_federation_sources** | Option<**Vec<uuid::Uuid>**> |  | [optional]
**jwt_federation_providers** | Option<**Vec<i32>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


