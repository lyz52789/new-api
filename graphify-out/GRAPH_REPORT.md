# Graph Report - gsd-sync-new-api  (2026-12-08)

## Corpus Check
- Large corpus: 1075 files · ~797,418 words. Semantic extraction will be expensive (many Claude tokens). Consider running on a subfolder.

## Summary
- 7147 nodes · 20640 edges · 362 communities (247 shown, 48 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 976 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `faeab5f5`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 25
- Community 26
- Community 27
- Community 28
- Community 29
- Community 30
- Community 31
- Community 32
- Community 33
- Community 34
- Community 35
- Community 36
- Community 37
- Community 38
- Community 39
- Community 40
- Community 41
- Community 42
- Community 43
- Community 44
- Community 45
- Community 46
- Community 47
- Community 48
- Community 49
- Community 50
- Community 51
- Community 52
- Community 53
- Community 54
- Community 55
- Community 56
- Community 57
- Community 58
- Community 59
- Community 60
- Community 61
- Community 62
- Community 63
- Community 64
- Community 65
- Community 66
- Community 67
- Community 68
- Community 69
- Community 70
- Community 71
- Community 72
- Community 73
- Community 74
- Community 75
- Community 76
- Community 77
- Community 78
- Community 79
- Community 80
- Community 81
- Community 82
- Community 83
- Community 84
- Community 85
- Community 86
- Community 87
- Community 88
- Community 89
- Community 90
- Community 91
- Community 92
- Community 93
- Community 94
- Community 95
- Community 96
- Community 97
- Community 98
- Community 99
- Community 100
- Community 101
- Community 102
- Community 103
- Community 104
- Community 105
- Community 106
- Community 107
- Community 108
- Community 109
- Community 110
- Community 111
- Community 112
- Community 113
- Community 114
- Community 115
- Community 116
- Community 117
- Community 118
- Community 119
- Community 120
- Community 121
- Community 122
- Community 123
- Community 124
- Community 125
- Community 126
- Community 127
- Community 128
- Community 129
- Community 130
- Community 131
- Community 132
- Community 133
- Community 134
- Community 135
- Community 136
- Community 137
- Community 138
- Community 139
- Community 140
- Community 141
- Community 142
- Community 143
- Community 144
- Community 145
- Community 146
- Community 147
- Community 148
- Community 149
- Community 150
- Community 151
- Community 152
- Community 153
- Community 154
- Community 155
- Community 156
- Community 157
- Community 158
- Community 159
- Community 160
- Community 161
- Community 162
- Community 163
- Community 164
- Community 165
- Community 166
- Community 167
- Community 168
- Community 169
- Community 170
- Community 171
- Community 172
- Community 173
- Community 174
- Community 175
- Community 176
- Community 177
- Community 178
- Community 179
- Community 180
- Community 181
- Community 182
- Community 183
- Community 184
- Community 185
- Community 186
- Community 187
- Community 188
- Community 189
- Community 190
- Community 191
- Community 192
- Community 193
- Community 194
- Community 195
- Community 196
- Community 197
- Community 198
- Community 199
- Community 200
- Community 201
- Community 202
- Community 203
- Community 204
- Community 205
- Community 206
- Community 207
- Community 208
- Community 209
- Community 210
- Community 211
- Community 212
- Community 213
- Community 214
- Community 215
- Community 216
- Community 217
- Community 218
- Community 219
- Community 220
- Community 221
- Community 222
- Community 223
- Community 224
- Community 225
- Community 226
- Community 227
- Community 228
- Community 229
- Community 230
- Community 231
- Community 232
- Community 233
- Community 234
- Community 235
- Community 236
- Community 237
- Community 238
- Community 239
- Community 240
- Community 241
- Community 242
- Community 243
- Community 244
- Community 245
- Community 246
- Community 247
- Community 248
- Community 249
- Community 250
- Community 251
- Community 252
- Community 253
- Community 254
- Community 255
- Community 256
- Community 257
- Community 258
- Community 259
- Community 260
- Community 261
- Community 262
- Community 263
- Community 264
- Community 265
- Community 266
- Community 268
- Community 269
- Community 270
- Community 271
- Community 272
- Community 273
- Community 274
- Community 275
- Community 276
- Community 277
- Community 278
- Community 279
- Community 280
- Community 281
- Community 282
- Community 283
- Community 284
- Community 285
- Community 286
- Community 287
- Community 288
- Community 289
- Community 290
- Community 291
- Community 292
- Community 293
- Community 294
- Community 310

## God Nodes (most connected - your core abstractions)
1. `RelayInfo` - 690 edges
2. `showError()` - 276 edges
3. `showSuccess()` - 220 edges
4. `Unmarshal()` - 166 edges
5. `ApiError()` - 163 edges
6. `SysLog()` - 160 edges
7. `NewAPIError` - 154 edges
8. `Marshal()` - 134 edges
9. `API` - 119 edges
10. `Usage` - 113 edges

## Surprising Connections (you probably didn't know these)
- `Any2Type()` --references--> `T()`  [EXTRACTED]
  common/utils.go → i18n/i18n.go
- `GetAllChannels()` --calls--> `CountAllTags()`  [EXTRACTED]
  controller/channel.go → model/channel.go
- `GetAllChannels()` --calls--> `GetPaginatedTags()`  [EXTRACTED]
  controller/channel.go → model/channel.go
- `DeleteCustomOAuthProvider()` --calls--> `DeleteCustomOAuthProvider()`  [EXTRACTED]
  controller/custom_oauth.go → model/custom_oauth_provider.go
- `DeleteCustomOAuthProvider()` --calls--> `GetBindingCountByProviderId()`  [EXTRACTED]
  controller/custom_oauth.go → model/user_oauth_binding.go

## Import Cycles
- None detected.

## Communities (362 total, 48 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.03
Nodes (136): handleSubmit(), TwoFAVerification(), ChatsSetting(), onRefresh(), ACCESS_DENIED_TEMPLATES, ACCESS_POLICY_TEMPLATES, CustomOAuthSetting(), DISCOVERY_FIELD_LABELS (+128 more)

### Community 1 - "Community 1"
Cohesion: 0.02
Nodes (58): TaskAdaptor, processFormMap(), HasImage, HasPrompt, JsonRawMessageToString(), Marshal(), Unmarshal(), TaskInfo (+50 more)

### Community 2 - "Community 2"
Cohesion: 0.04
Nodes (134): ApiError(), ApiErrorMsg(), ApiSuccess(), GetPageQuery(), AdminBindSubscriptionRequest, AdminCreateUserSubscriptionRequest, AdminUpdateSubscriptionPlanStatusRequest, GetAffiliateCommissionRecords() (+126 more)

### Community 3 - "Community 3"
Cohesion: 0.05
Nodes (90): SetContextKey(), Usage, net/http.Response, LogError(), aliImageHandler(), Adaptor, RerankHandler(), baiduEmbeddingHandler() (+82 more)

### Community 4 - "Community 4"
Cohesion: 0.02
Nodes (21): Adaptor, Adaptor, AudioRequest, OpenAIResponsesRequest, StreamOptions, Adaptor, io.Reader, Adaptor (+13 more)

### Community 5 - "Community 5"
Cohesion: 0.03
Nodes (34): Adaptor, GetImage(), DeleteHistoryLogs(), GetLogByKey(), GetLogsSelfStat(), GetLogsStat(), SearchAllLogs(), SearchUserLogs() (+26 more)

### Community 6 - "Community 6"
Cohesion: 0.04
Nodes (68): CardPro(), CardTable(), CompactModeToggle(), generateUniqueId, JSONEditor(), ChannelSelectorModal, ChannelsPage(), ModelSelectModal() (+60 more)

### Community 7 - "Community 7"
Cohesion: 0.06
Nodes (70): ReaderOnly(), DeepCopy(), GetBodyStorage(), GetPointer(), Playground(), addUsedChannel(), fastTokenCountMetaForPricing(), geminiRelayHandler() (+62 more)

### Community 8 - "Community 8"
Cohesion: 0.06
Nodes (91): TestJsonRawMessageToString(), TestGeminiChatRequest_IsStream(), testing.T, TestApplyDeepSeekV4ClaudeThinkingSuffix(), TestApplyDeepSeekV4OpenAIThinkingSuffix(), ApplyParamOverride(), assertJSONEqual(), TestApplyParamOverrideAppendObjectMergeKeepOrigin() (+83 more)

### Community 9 - "Community 9"
Cohesion: 0.05
Nodes (58): UserInfoHeader(), openCodexUsageModal(), ModelTestModal(), ViewLogsModal(), DeleteRedemptionModal(), getRedemptionsColumns(), isExpired(), renderStatus() (+50 more)

### Community 10 - "Community 10"
Cohesion: 0.04
Nodes (76): ApiErrorI18n(), ApiSuccessI18n(), GetRandomString(), ValidateNumericCode(), GenerateKey(), VerifyCodeWithKey(), GetChannelKey(), validateTwoFactorAuth() (+68 more)

### Community 11 - "Community 11"
Cohesion: 0.04
Nodes (49): App(), Dashboard, OAuth2Callback(), PasswordResetConfirm(), handleSubmit(), Loading(), SetupCheck(), DeploymentAccessGuard() (+41 more)

### Community 12 - "Community 12"
Cohesion: 0.04
Nodes (42): BillingSettler, ClaudeConvertInfo, Adaptor, supportsAliAnthropicMessages(), oaiImage2AliImageRequest(), getBaiduAccessToken(), checkIfChatComplete(), convertCozeChatRequest() (+34 more)

### Community 13 - "Community 13"
Cohesion: 0.03
Nodes (12): Adaptor, Adaptor, ClaudeRequest, GeminiChatRequest, GeminiChatSafetySettings, applyDeepSeekV4ClaudeThinkingSuffix(), removeFunctionResponseID(), copyRequest() (+4 more)

### Community 14 - "Community 14"
Cohesion: 0.04
Nodes (64): SecureVerificationModal(), ChannelKeyDisplay(), parseChannelKeys(), ChannelsActions(), getChannelsColumns(), getUpstreamUpdateMeta(), isRequestPassThroughEnabled(), renderMultiKeyStatus() (+56 more)

### Community 15 - "Community 15"
Cohesion: 0.04
Nodes (40): Password2Hash(), ValidatePasswordAndHash(), findOrCreateOAuthUser(), checkTelegramAuthorization(), TelegramBind(), TelegramLogin(), getWeChatIdByCode(), WeChatAuth() (+32 more)

### Community 16 - "Community 16"
Cohesion: 0.06
Nodes (62): Actor, AssetGroupBinding, ContentItem, MediaURL, responsePayload, responseTask, ActivateVolcAssetActor(), activateVolcAssetActor() (+54 more)

### Community 17 - "Community 17"
Cohesion: 0.05
Nodes (58): formatDuration(), formatResetPeriod(), getSubscriptionsColumns(), renderDuration(), renderEnabled(), renderOperations(), renderPaymentConfig(), renderPlanTitle() (+50 more)

### Community 18 - "Community 18"
Cohesion: 0.06
Nodes (49): Home, PasswordResetForm(), FooterBar(), ThemeToggle(), NoticeModal(), PageLayout(), routerMap, SiderBar() (+41 more)

### Community 19 - "Community 19"
Cohesion: 0.06
Nodes (73): ConditionOperation, ParamOperation, paramOverrideAuditRecorder, ParamOverrideReturnError, pruneObjectsOptions, syncTarget, github.com/tidwall/gjson.Result, applyOperations() (+65 more)

### Community 20 - "Community 20"
Cohesion: 0.06
Nodes (52): ConsoleSetting, GetStatus(), getSessionUser(), PasskeyDelete(), PasskeyLoginBegin(), PasskeyLoginFinish(), PasskeyRegisterBegin(), PasskeyRegisterFinish() (+44 more)

### Community 21 - "Community 21"
Cohesion: 0.04
Nodes (50): GetJsonType(), ChatCompletionsStreamResponseChoiceDelta, ChatCompletionsStreamResponseSimple, CompletionsStreamResponse, FlexibleEmbeddingResponse, FlexibleEmbeddingResponseItem, FunctionResponse, GeneralErrorResponse (+42 more)

### Community 22 - "Community 22"
Cohesion: 0.06
Nodes (52): NormalizeBillingPreference(), AdminUpsertSubscriptionPlanRequest, GetSubscriptionSelf(), SubscriptionPlanDTO, gorm.io/gorm.DB, Channel, GetDBTimestamp(), AdminBindSubscription() (+44 more)

### Community 23 - "Community 23"
Cohesion: 0.08
Nodes (41): LoginForm(), handleSubmit(), RegisterForm(), handleSubmit(), LinuxDoIcon(), OIDCIcon(), WeChatIcon(), AccountManagement() (+33 more)

### Community 24 - "Community 24"
Cohesion: 0.06
Nodes (42): DecrementDiskFiles(), IncrementDiskFiles(), refCountedMutex, MessageFile, image.Config, sync.Mutex, GetChannelPollingLock(), buildClaudeFileMessage() (+34 more)

### Community 25 - "Community 25"
Cohesion: 0.07
Nodes (51): ScrollableContainer, AnnouncementsPanel(), ApiInfoPanel(), ChartsPanel(), DashboardHeader(), FaqPanel(), Dashboard(), SearchModal() (+43 more)

### Community 26 - "Community 26"
Cohesion: 0.06
Nodes (48): UnmarshalJsonStr(), StringToByteSlice(), TestGetOptionsRedactsVolcAssetSecret(), ClaudeResponse, ChatCompletionsStreamResponse, TestResponsesStreamResponseAcceptsObjectArguments(), github.com/gorilla/websocket.Conn, strings.Builder (+40 more)

### Community 27 - "Community 27"
Cohesion: 0.05
Nodes (35): GenerateBackupCodes(), GenerateQRCodeData(), generateRandomBackupCode(), GenerateTOTPSecret(), Get2FAIssuer(), HashBackupCode(), NormalizeBackupCode(), ValidateBackupCode() (+27 more)

### Community 28 - "Community 28"
Cohesion: 0.05
Nodes (28): context.CancelFunc, net/http.Request, requestPayload, responsePayload, responseTask, TaskAdaptor, TaskAdaptor, DoRequest() (+20 more)

### Community 29 - "Community 29"
Cohesion: 0.09
Nodes (50): EditRedemptionModal(), AddEditSubscriptionModal(), durationUnitOptions, resetPeriodOptions, EditTokenModal(), EditUserModal(), displayAmountToQuota(), getQuotaPerUnit() (+42 more)

### Community 30 - "Community 30"
Cohesion: 0.06
Nodes (56): AWS_BEDROCK_ANTHROPIC_COMPAT_TEMPLATE, buildConditionPayload(), buildPruneObjectsValueText(), buildReturnErrorValueText(), buildSyncTargetSpec(), BUILTIN_FIELD_SECTIONS, CONDITION_MODE_OPTIONS, CONDITION_MODE_VALUES (+48 more)

### Community 31 - "Community 31"
Cohesion: 0.06
Nodes (53): OAuthKey, AddChannel(), BatchSetChannelTag(), clearChannelInfo(), CopyChannel(), DeleteChannel(), DeleteChannelBatch(), DeleteDisabledChannel() (+45 more)

### Community 32 - "Community 32"
Cohesion: 0.04
Nodes (6): Adaptor, CohereRerankRequest, RerankRequest, Adaptor, requestConvertRerank2Cohere(), Adaptor

### Community 33 - "Community 33"
Cohesion: 0.09
Nodes (41): ClaudeResponseInfo, GetTimestamp(), OpenAITextResponse, ResolveHeaderOverride(), awsHandler(), awsModelCanCrossRegion(), awsModelCrossRegion(), awsStreamHandler() (+33 more)

### Community 34 - "Community 34"
Cohesion: 0.08
Nodes (28): bytes.Buffer, FullClientRequest(), NewMessage(), NewMessageFromBytes(), ReceiveMessage(), generateRequestID(), getContentTypeByEncoding(), handleTTSWebSocketResponse() (+20 more)

### Community 35 - "Community 35"
Cohesion: 0.09
Nodes (41): Monitor(), InitRedisClient(), FatalLog(), SysLog(), AutomaticallyTestChannels(), MigrateConsoleSetting(), TestStatus(), generateDefaultSidebarConfig() (+33 more)

### Community 36 - "Community 36"
Cohesion: 0.07
Nodes (20): String2Int(), PatchChannel, UpdateAbilityStatusByTag(), BatchDeleteChannels(), BatchSetChannelTag(), CleanupChannelPollingLocks(), CountAllTags(), DeleteChannelByStatus() (+12 more)

### Community 37 - "Community 37"
Cohesion: 0.10
Nodes (35): SafeSendBool(), init(), RelayCtxGo(), GeneralSetting, getScannerBufferSize(), StreamScannerHandler(), buildSSEBody(), setupStreamTest() (+27 more)

### Community 38 - "Community 38"
Cohesion: 0.13
Nodes (22): parseSeedanceActorId(), seedancePublicToken(), CreateSeedanceAsset(), CreateSeedanceAuthorizationSession(), decodeSeedanceAssetRequest(), DeleteSeedanceAsset(), GetSeedanceAsset(), GetSeedanceAuthorizationResult() (+14 more)

### Community 39 - "Community 39"
Cohesion: 0.07
Nodes (34): AliMetadata, AliVideoInput, AliVideoOutput, AliVideoParameters, AliVideoRequest, AliVideoResponse, requestPayload, BoolValue (+26 more)

### Community 40 - "Community 40"
Cohesion: 0.08
Nodes (32): ContentEmbedding, FunctionCallingConfig, FunctionCallingConfigMode, FunctionCall, GeminiBatchEmbeddingRequest, GeminiChatResponse, GeminiEmbeddingRequest, GeminiPart (+24 more)

### Community 41 - "Community 41"
Cohesion: 0.08
Nodes (29): GenerateHMAC(), RedisHGetObj(), RedisHSetObj(), RedisKeyCacheSeconds(), GetSubscription(), GetUsage(), BatchDeleteTokens(), cacheDecrTokenQuota() (+21 more)

### Community 42 - "Community 42"
Cohesion: 0.07
Nodes (28): EmbedFolder(), embedFileSystem, MessageWithRequestId(), RelayNotFound(), embed.FS, github.com/gin-contrib/static.ServeFileSystem, github.com/gin-gonic/gin.Engine, net/http.File (+20 more)

### Community 43 - "Community 43"
Cohesion: 0.09
Nodes (25): GenerateRandomKey(), fakeSeedanceAuthorizationService, LogFileInfo, LogFilesResponse, newDefaultSeedanceActorController(), newDefaultSeedanceAssetController(), ActorAuthorizationInvitationDetails, ActorAuthorizationSession (+17 more)

### Community 44 - "Community 44"
Cohesion: 0.12
Nodes (19): fakeSeedanceAssetService, AssetError, AssetFilter, CreateVisualValidateSessionRequest, CreateVisualValidateSessionResponse, GetVisualValidateResultRequest, GetVisualValidateResultResponse, modelAssetGroupRepository (+11 more)

### Community 45 - "Community 45"
Cohesion: 0.12
Nodes (38): applyAllChannelUpstreamModelUpdatesResult, applyChannelUpstreamModelUpdatesRequest, ApplyAllChannelUpstreamModelUpdates(), ApplyChannelUpstreamModelUpdates(), applyChannelUpstreamModelUpdates(), applySelectedModelChanges(), buildUpstreamModelUpdateTaskNotificationContent(), checkAndPersistChannelUpstreamModelUpdates() (+30 more)

### Community 46 - "Community 46"
Cohesion: 0.06
Nodes (7): BaiduEmbeddingRequest, Adaptor, EmbeddingRequest, Adaptor, OllamaEmbeddingRequest, embeddingRequestOpenAI2Baidu(), requestOpenAI2Embeddings()

### Community 47 - "Community 47"
Cohesion: 0.12
Nodes (35): RelayMidjourney(), ActionButton, ImgUrls, MidjourneyDto, MidjourneyRequest, MidjourneyResponse, MidjourneyResponseWithStatusCode, Properties (+27 more)

### Community 48 - "Community 48"
Cohesion: 0.14
Nodes (29): modelAssetAuthorizationRepository, CompleteVolcAssetAuthorization(), ExpireVolcAssetAuthorization(), FindPendingVolcAssetAuthorization(), HasPendingVolcAssetAuthorization(), StartVolcAssetAuthorization(), authorizationDigest(), mustStartVolcAssetAuthorization() (+21 more)

### Community 49 - "Community 49"
Cohesion: 0.07
Nodes (9): Adaptor, Adaptor, ImageRequest, isSyncImageModel(), getImageBase64sFromForm(), oaiFormEdit2AliImageEdit(), isOldWanModel(), isWanModel() (+1 more)

### Community 50 - "Community 50"
Cohesion: 0.05
Nodes (37): axios, clsx, dayjs, @douyinfe/semi-illustrations, @douyinfe/semi-ui, history, katex, prop-types (+29 more)

### Community 51 - "Community 51"
Cohesion: 0.07
Nodes (17): GeneralOpenAIRequest, Message, StreamOptions, OllamaGenerateRequest, requestOpenAI2Ali(), requestOpenAI2Baidu(), requestOpenAI2Cohere(), requestOpenAI2Mistral() (+9 more)

### Community 52 - "Community 52"
Cohesion: 0.13
Nodes (33): InitOptionMap(), updatePricing(), CompletionRatioInfo, ContainPriceOrRatio(), ModelPriceHelper(), ModelPriceHelperPerCall(), modelPriceNotConfiguredError(), calculateAudioQuota() (+25 more)

### Community 53 - "Community 53"
Cohesion: 0.08
Nodes (26): ChannelType2APIType(), GetDefaultEndpointInfo(), EndpointInfo, GetEndpointTypesByChannelType(), TestDoubaoVideoUsesOpenAIVideoEndpoint(), IsImageGenerationModel(), IsOpenAIResponseOnlyModel(), GetChannelTypeName() (+18 more)

### Community 54 - "Community 54"
Cohesion: 0.12
Nodes (32): countCommissionRecords(), insertAffiliateTopUp(), insertAffiliateUser(), TestAffiliateDashboardCountsInviteRelations(), TestCreateAffiliateCommissionForTopUp_CreatesPendingCommission(), TestManualCompleteTopUp_DoesNotCreateAffiliateCommission(), TestRechargeWaffo_CreatesAffiliateCommission(), countUserSubscriptionsForPaymentGuardTest() (+24 more)

### Community 55 - "Community 55"
Cohesion: 0.07
Nodes (23): CleanupBodyStorage(), github.com/gin-gonic/gin.HandlerFunc, BodyStorageCleanup(), CORS(), PoweredBy(), TestCORSAllowsCrossOriginPatchRequests(), DisableCache(), EmailVerificationRateLimit() (+15 more)

### Community 56 - "Community 56"
Cohesion: 0.09
Nodes (28): DecrementMemoryBuffers(), GetDiskCacheConfig(), GetDiskCacheMaxSizeBytes(), GetDiskCacheStats(), DiskCacheStats, IncrementDiskCacheHits(), IncrementMemoryBuffers(), IncrementMemoryCacheHits() (+20 more)

### Community 57 - "Community 57"
Cohesion: 0.12
Nodes (27): GetEnvOrDefault(), GetEnvOrDefaultBool(), GetEnvOrDefaultString(), initConstantEnv(), InitEnv(), printHelp(), StartPyroScope(), StartChannelUpstreamModelUpdateTask() (+19 more)

### Community 58 - "Community 58"
Cohesion: 0.13
Nodes (21): PageInfo, RecordTopupSuccess(), AffiliateDashboard, CalculateAffiliateCommissionCents(), CreateAffiliateCommissionForTopUp(), GetAffiliateCommissionRecords(), moneyYuanToCents(), CommissionRecord (+13 more)

### Community 59 - "Community 59"
Cohesion: 0.13
Nodes (26): RedisDelKey(), RedisHIncrBy(), RedisHSetField(), UserSetting, cacheDecrUserQuota(), cacheGetUserBase(), cacheIncrUserQuota(), GetUserCache() (+18 more)

### Community 60 - "Community 60"
Cohesion: 0.11
Nodes (19): Monitor, fetchGroupData(), getAndDecode(), GetUptimeKumaStatus(), UptimeGroupResult, AssetAPIError, assetRoundTripFunc, VolcAssetClient (+11 more)

### Community 61 - "Community 61"
Cohesion: 0.07
Nodes (21): IsLinuxDOIdAlreadyTaken(), init(), discordOAuthResponse, discordUser, init(), gitHubOAuthResponse, gitHubUser, init() (+13 more)

### Community 62 - "Community 62"
Cohesion: 0.11
Nodes (21): GetContextKey(), GetContextKeyBool(), GetContextKeyInt(), GetContextKeyString(), GetContextKeyStringMap(), GetContextKeyStringSlice(), GetContextKeyTime(), multipartMemoryLimit() (+13 more)

### Community 63 - "Community 63"
Cohesion: 0.09
Nodes (26): UpdateOption(), ResetModelRatio(), UpdateOption(), updateOptionMap(), Chats2JsonString(), UpdateChatsByJsonString(), AutomaticDisableKeywordsFromString(), AutomaticDisableKeywordsToString() (+18 more)

### Community 64 - "Community 64"
Cohesion: 0.34
Nodes (30): countLogs(), getLastLog(), getSubscriptionUsed(), getTokenRemainQuota(), getTokenUsedQuota(), getUserQuota(), makeTask(), seedChannel() (+22 more)

### Community 65 - "Community 65"
Cohesion: 0.13
Nodes (18): CreateBodyStorage(), CreateBodyStorageFromReader(), newDiskStorage(), newDiskStorageFromReader(), newMemoryStorage(), BodyStorage, GetDiskCachePath(), GetDiskCacheThresholdBytes() (+10 more)

### Community 66 - "Community 66"
Cohesion: 0.17
Nodes (27): CreemAdaptor, CreemCheckoutRequest, CreemCheckoutResponse, CreemPayRequest, CreemProduct, CreemWebhookEvent, CreemWebhook(), genCreemLink() (+19 more)

### Community 67 - "Community 67"
Cohesion: 0.10
Nodes (13): database/sql/driver.Value, Properties, SyncTaskQueryParams, Task, Properties, TaskCountAllTasks(), TaskCountAllUserTask(), TaskGetAllTasks() (+5 more)

### Community 68 - "Community 68"
Cohesion: 0.15
Nodes (22): FloatingButtons(), MessageActions(), OptimizedDebugPanel, OptimizedMessageActions, OptimizedMessageContent, OptimizedSettingsPanel, ERROR_MESSAGES, MESSAGE_ROLES (+14 more)

### Community 69 - "Community 69"
Cohesion: 0.07
Nodes (29): autoprefixer, code-inspector-plugin, @douyinfe/vite-plugin-semi, eslint, eslint-plugin-header, eslint-plugin-react-hooks, postcss, prettier (+21 more)

### Community 70 - "Community 70"
Cohesion: 0.11
Nodes (25): videoPriceKey, forceSeedanceAliasResolution(), hasVideoInMetadata(), TestConvertToRequestPayloadPreservesAssetReferences(), TestEstimateBillingUsesForced4KAliasBasePrice(), TestEstimateBillingUsesSeedance15SilentUnitPrice(), TestForceSeedance480PRejects4KConflict(), TestForceSeedanceAliasResolution() (+17 more)

### Community 71 - "Community 71"
Cohesion: 0.15
Nodes (27): affinityFingerprint(), appendChannelAffinityTemplateAdminInfo(), buildChannelAffinityCacheKeySuffix(), buildChannelAffinityKeyHint(), channelAffinityUsageCacheEntryKey(), channelAffinityUsageCacheStatsLock(), cloneStringAnyMap(), extractChannelAffinityValue() (+19 more)

### Community 72 - "Community 72"
Cohesion: 0.17
Nodes (15): SelectableButtonGroup(), PricingDisplaySettings(), PricingEndpointTypes(), PricingGroups(), PricingQuotaTypes(), PricingTags(), PricingVendors(), PricingSidebar() (+7 more)

### Community 73 - "Community 73"
Cohesion: 0.14
Nodes (24): GetUUID(), GeminiSettings, clampThinkingBudget(), clampThinkingBudgetByEffort(), cleanFunctionParameters(), cleanFunctionParametersShallow(), cleanFunctionParametersWithDepth(), convertToolChoiceToGeminiConfig() (+16 more)

### Community 74 - "Community 74"
Cohesion: 0.14
Nodes (18): RelayCreateAsset(), RelayCreateVisualValidateSession(), RelayDeleteAsset(), RelayGetAsset(), RelayGetVisualValidateResult(), RelayListAssets(), RelayUpdateAsset(), AssetHandler (+10 more)

### Community 75 - "Community 75"
Cohesion: 0.19
Nodes (22): EMPTY_CANDIDATE_MODEL_NAMES, ModelPricingEditor(), buildModelState(), buildOptionalFieldToggles(), buildPreviewRows(), buildSummaryText(), EMPTY_CANDIDATE_MODEL_NAMES, EMPTY_MODEL (+14 more)

### Community 76 - "Community 76"
Cohesion: 0.11
Nodes (20): StringsContains(), GetGroups(), GetUserGroups(), filterPricingByUsableGroups(), GetPricing(), HandleGroupRatio(), GetUserAutoGroup(), GetUserGroupRatio() (+12 more)

### Community 77 - "Community 77"
Cohesion: 0.16
Nodes (25): AIProxyUserOverviewResponse, APGC2DGPTUsageResponse, API2GPTUsageResponse, GetAuthHeader(), GetClaudeAuthHeader(), GetResponseBody(), updateChannelAIGC2DBalance(), updateChannelAIProxyBalance() (+17 more)

### Community 78 - "Community 78"
Cohesion: 0.22
Nodes (10): context.Context, LogDebug(), AccessDeniedError, OAuthError, OAuthToken, OAuthUser, NewOAuthError(), NewOAuthErrorWithRaw() (+2 more)

### Community 79 - "Community 79"
Cohesion: 0.14
Nodes (15): K, GroupRatioSetting, CheckGroupRatio(), ContainsGroupRatio(), GetGroupRatioSetting(), GroupGroupRatio2JSONString(), GroupRatio2JSONString(), init() (+7 more)

### Community 80 - "Community 80"
Cohesion: 0.12
Nodes (20): OpenAIVideoConverter, GetByOnlyTaskId(), GetByTaskId(), GetByTaskIds(), TaskStatus, RecordExist(), TaskAdaptor, GetTaskAdaptor() (+12 more)

### Community 81 - "Community 81"
Cohesion: 0.13
Nodes (16): GetStringIfEmpty(), T(), Distribute(), extractModelNameFromGeminiPath(), getModelFromRequest(), getModelRequest(), ModelRequest, withCompactModelSuffix() (+8 more)

### Community 82 - "Community 82"
Cohesion: 0.20
Nodes (22): bytePlusVideoSaleCalculator, GetModelEnableGroups(), GetModelQuotaTypes(), attachVideoPricing(), GetPricing(), GetVendors(), Pricing, newBytePlusVideoSaleCalculator() (+14 more)

### Community 83 - "Community 83"
Cohesion: 0.17
Nodes (22): parseCodexOAuthKey(), RefreshCodexChannelCredential(), runCodexCredentialAutoRefreshOnce(), StartCodexCredentialAutoRefreshTask(), buildCodexAuthorizeURL(), CreateCodexOAuthAuthorizationFlow(), createStateHex(), decodeJWTClaims() (+14 more)

### Community 84 - "Community 84"
Cohesion: 0.15
Nodes (17): operationResponse, operationVideo, submitResponse, VeoImageInput, VeoInstance, VeoParameters, VeoRequestPayload, ParseVeoDurationSeconds() (+9 more)

### Community 85 - "Community 85"
Cohesion: 0.14
Nodes (12): SkeletonWrapper(), ActionButtons(), HeaderLogo(), HeaderBar(), LanguageSelector(), MobileMenuButton(), Navigation(), NewYearButton() (+4 more)

### Community 86 - "Community 86"
Cohesion: 0.17
Nodes (20): ColumnSelectorModal(), buildChannelAffinityTooltip(), buildStreamStatusTooltip(), colors, formatRatio(), formatTokenCount(), getLogsColumns(), getPromptCacheSummary() (+12 more)

### Community 87 - "Community 87"
Cohesion: 0.12
Nodes (18): DeleteKey(), GenerateVerificationCode(), RegisterVerificationCodeWithKey(), removeExpiredPairs(), verificationValue, GetAbout(), GetHomePageContent(), GetMidjourney() (+10 more)

### Community 88 - "Community 88"
Cohesion: 0.14
Nodes (13): accessConditionItem, accessPolicyPayload, CreateCustomOAuthProvider(), DeleteCustomOAuthProvider(), GetAllCustomOAuthProviders(), GetCustomOAuthProviderBySlug(), GetEnabledCustomOAuthProviders(), CustomOAuthProvider (+5 more)

### Community 89 - "Community 89"
Cohesion: 0.20
Nodes (18): ConfigManager(), clearConfig(), exportConfig(), getConfigTimestamp(), hasStoredConfig(), importConfig(), loadConfig(), loadMessages() (+10 more)

### Community 90 - "Community 90"
Cohesion: 0.13
Nodes (12): HybridCacheConfig, IntCodec, JSONCodec, Namespace, StringCodec, ValueCodec, github.com/samber/hot.HotCache, HybridCache (+4 more)

### Community 91 - "Community 91"
Cohesion: 0.22
Nodes (20): BuildInToolInfo, RerankerInfo, ResponsesUsageInfo, TaskRelayInfo, ThinkingContentInfo, TokenCountMeta, Request, cloneRequestHeaders() (+12 more)

### Community 92 - "Community 92"
Cohesion: 0.13
Nodes (15): InMemoryRateLimiter, ParseRedisOption(), RedisDel(), RedisGet(), RedisIncr(), RedisSet(), time.Duration, slowReader (+7 more)

### Community 93 - "Community 93"
Cohesion: 0.15
Nodes (19): isCreemTopUpEnabled(), isCreemWebhookConfigured(), isCreemWebhookEnabled(), isEpayTopUpEnabled(), isEpayWebhookConfigured(), isEpayWebhookEnabled(), isStripeTopUpEnabled(), isStripeWebhookEnabled() (+11 more)

### Community 94 - "Community 94"
Cohesion: 0.20
Nodes (19): assetAPICall, fakeAssetAPI, fakeAssetGroupRepository, NewAssetHandler(), newAssetHandlerContext(), TestAssetHandlerCreatesAsset(), TestAssetHandlerCreatesValidationSession(), TestAssetHandlerHidesCrossGroupAsset() (+11 more)

### Community 95 - "Community 95"
Cohesion: 0.12
Nodes (9): BaseRequest, DetectFileType(), FileMeta, FileType, TokenCountMeta, NewFileMeta(), NewImageFileMeta(), RequestMeta (+1 more)

### Community 96 - "Community 96"
Cohesion: 0.10
Nodes (7): Adaptor, imageRequestPayload, LogoInfo, getPayloadHash(), hmacSHA256(), SetPayloadHash(), Sign()

### Community 97 - "Community 97"
Cohesion: 0.17
Nodes (20): StatusCodeRange, AutomaticDisableStatusCodesFromString(), AutomaticDisableStatusCodesToString(), AutomaticRetryStatusCodesFromString(), AutomaticRetryStatusCodesToString(), IsAlwaysSkipRetryStatusCode(), ParseHTTPStatusCodeRanges(), parseHTTPStatusCodeToken() (+12 more)

### Community 98 - "Community 98"
Cohesion: 0.16
Nodes (17): IsValidateRole(), github.com/gin-gonic/gin.RouterGroup, AdminAuth(), authHelper(), RootAuth(), TokenAuthReadOnly(), TryUserAuth(), UserAuth() (+9 more)

### Community 99 - "Community 99"
Cohesion: 0.20
Nodes (15): UnmarshalBodyReusable(), OpenAIResponsesCompactionRequest, KlingRequestConvert(), GetAndValidateClaudeRequest(), GetAndValidateEmbeddingRequest(), GetAndValidateGeminiBatchEmbeddingRequest(), GetAndValidateGeminiEmbeddingRequest(), GetAndValidateGeminiRequest() (+7 more)

### Community 100 - "Community 100"
Cohesion: 0.17
Nodes (18): MapToJsonStr(), SysError(), DeleteOldLog(), formatUserLogs(), GetLogByTokenId(), GetUserLogs(), Log, RecordTaskBillingLog() (+10 more)

### Community 101 - "Community 101"
Cohesion: 0.15
Nodes (4): Interface2String(), MediaInput, MediaContent, Message

### Community 102 - "Community 102"
Cohesion: 0.11
Nodes (14): GetRatioConfig(), github.com/gin-gonic/gin.H, exposedCache, CacheRatio2JSONString(), CreateCacheRatio2JSONString(), GetCacheRatioCopy(), GetCreateCacheRatioCopy(), IsExposeRatioEnabled() (+6 more)

### Community 104 - "Community 104"
Cohesion: 0.13
Nodes (16): FormatJsonSchema, FunctionRequest, Input, MessageImageUrl, MessageInputAudio, MessageVideoUrl, ResponseFormat, ToolCallRequest (+8 more)

### Community 105 - "Community 105"
Cohesion: 0.14
Nodes (15): APIError, ContainerConfig, DeploymentContainerConfig, DeploymentDetail, DeploymentLocation, DeploymentRequest, DeploymentResponse, ExtendDurationRequest (+7 more)

### Community 106 - "Community 106"
Cohesion: 0.25
Nodes (16): ActorManager(), actorStatusLabel(), AuthorizationCard(), authorizationStatus(), actorAuthorizationState(), AUTH_STATE, AUTHORIZATION_DURATION_OPTIONS, authorizationExpiryWarningDays() (+8 more)

### Community 107 - "Community 107"
Cohesion: 0.21
Nodes (15): ModelPricingTable(), PricingCardSkeleton(), CARD_STYLES, PricingCardView(), PricingTable(), getPricingTableColumns(), renderQuotaType(), renderSupportedEndpoints() (+7 more)

### Community 108 - "Community 108"
Cohesion: 0.21
Nodes (19): DecodeJson(), modelsDevCandidate, modelsDevCost, modelsDevModel, modelsDevProvider, buildDifferences(), buildModelsDevCandidate(), cloneFloatPtr() (+11 more)

### Community 109 - "Community 109"
Cohesion: 0.17
Nodes (17): GetJsonString(), AdminCompleteTopupRequest, AmountRequest, EpayRequest, SubscriptionEpayNotify(), SubscriptionEpayReturn(), SubscriptionEpayPayRequest, TestIsNonEpayPaymentMethodForEpayCallback() (+9 more)

### Community 110 - "Community 110"
Cohesion: 0.11
Nodes (12): LogStartupSuccess(), Any2Type(), GenerateRandomCharsKey(), GetIp(), GetNetworkIps(), GetTimeString(), IsRunningInContainer(), Max() (+4 more)

### Community 111 - "Community 111"
Cohesion: 0.16
Nodes (15): TopupGroupRatio2JSONString(), UpdateTopupGroupRatioByJSONString(), formatWaffoPancakeAmount(), getWaffoPancakeBuyerEmail(), getWaffoPancakePayMoney(), getWaffoPancakeReturnURL(), normalizeWaffoPancakeTopUpAmount(), RequestWaffoPancakeAmount() (+7 more)

### Community 112 - "Community 112"
Cohesion: 0.19
Nodes (18): TaskPlatform, UpdateTaskBulk(), GetAllUnFinishSyncTasks(), GetTimedOutUnfinishedTasks(), TaskBulkUpdateByID(), DispatchPlatformUpdate(), redactVideoResponseBody(), settleTaskBillingOnComplete() (+10 more)

### Community 113 - "Community 113"
Cohesion: 0.20
Nodes (16): checkMjTaskNeedUpdate(), GetAllMidjourney(), GetUserMidjourney(), UpdateMidjourneyTaskBulk(), CountAllTasks(), CountAllUserTask(), GetAllTasks(), GetAllUnFinishTasks() (+8 more)

### Community 114 - "Community 114"
Cohesion: 0.17
Nodes (18): formatWaffoAmount(), getWaffoCurrency(), getWaffoPayMoney(), getWaffoSDK(), getWaffoUserEmail(), handleWaffoPayment(), RequestWaffoAmount(), RequestWaffoPay() (+10 more)

### Community 115 - "Community 115"
Cohesion: 0.16
Nodes (18): hasCustomModelRatio(), cacheWriteTokensTotal(), calculateTextQuotaSummary(), TestCacheWriteTokensTotal(), TestCalculateTextQuotaSummaryHandlesLegacyClaudeDerivedOpenAIUsage(), TestCalculateTextQuotaSummaryKeepsPrePRClaudeOpenRouterBilling(), TestCalculateTextQuotaSummarySeparatesOpenRouterCacheCreationFromPromptBilling(), TestCalculateTextQuotaSummarySeparatesOpenRouterCacheReadFromPromptBilling() (+10 more)

### Community 116 - "Community 116"
Cohesion: 0.21
Nodes (13): Sha256Raw(), fakeAssetAuthorizationRepository, authorizationServiceFixture(), fixedAuthorizationTime(), TestAuthorizationServiceMapsExpiredLocalSession(), TestAuthorizationStatusDoesNotReturnGroupID(), TestCreateAuthorizationSessionRejectsMissingH5Data(), TestCreateAuthorizationSessionRejectsNonHTTPSH5Link() (+5 more)

### Community 117 - "Community 117"
Cohesion: 0.14
Nodes (12): GetPerformanceMonitorConfig(), SetPerformanceMonitorConfig(), PerformanceMonitorConfig, GetSystemStatus(), DiskSpaceInfo, StartSystemMonitor(), GetDiskSpaceInfo(), updateSystemStatus() (+4 more)

### Community 118 - "Community 118"
Cohesion: 0.13
Nodes (6): StreamEndReason, StreamErrorEntry, StreamStatus, sync.Once, StreamResult, newStreamResult()

### Community 119 - "Community 119"
Cohesion: 0.18
Nodes (13): TestRelayInfoGetFinalRequestRelayFormatFallsBackToConversionChain(), TestRelayInfoGetFinalRequestRelayFormatFallsBackToRelayFormat(), TestRelayInfoGetFinalRequestRelayFormatNilReceiver(), TestRelayInfoGetFinalRequestRelayFormatPrefersExplicitFinal(), cachedTokenRateModeByRelayFormat(), GetChannelAffinityUsageCacheStats(), ObserveChannelAffinityUsageCacheByRelayFormat(), buildChannelAffinityStatsContextForTest() (+5 more)

### Community 120 - "Community 120"
Cohesion: 0.16
Nodes (14): ClearChannelAffinityCache(), GetChannelAffinityCacheStats(), GetChannelAffinityUsageCacheStats(), ChannelAffinitySetting, ClearChannelAffinityCacheAll(), ClearChannelAffinityCacheByRuleName(), getChannelAffinityCache(), GetChannelAffinityCacheStats() (+6 more)

### Community 121 - "Community 121"
Cohesion: 0.19
Nodes (13): AddRedemption(), DeleteInvalidRedemption(), DeleteRedemption(), GetRedemption(), UpdateRedemption(), validateExpiredTime(), Redemption, DeleteInvalidRedemptions() (+5 more)

### Community 122 - "Community 122"
Cohesion: 0.22
Nodes (17): AcceptSeedancePublicAuthorizationConsent(), CreateSeedanceActor(), CreateSeedanceActorAsset(), CreateSeedanceActorAuthorizationSession(), DeleteSeedanceActor(), DeleteSeedanceActorAsset(), GetSeedanceActorAsset(), GetSeedanceActorAuthorization() (+9 more)

### Community 123 - "Community 123"
Cohesion: 0.22
Nodes (16): buildVideoDataURL(), ensureAPIKey(), extractGeminiVideoURLFromGeneratedSamples(), extractGeminiVideoURLFromMap(), extractGeminiVideoURLFromPayload(), extractGeminiVideoURLFromResponse(), extractGeminiVideoURLFromTaskData(), extractVertexVideoURLFromPayload() (+8 more)

### Community 124 - "Community 124"
Cohesion: 0.13
Nodes (15): FetchReq, GoAPIFetchResponseData, GoAPITaskResponse, GoAPITaskResponseData, SunoDataResponse, SunoSubmitReq, SunoGoAPISubmitReq, SunoGoAPISubmitReqInput (+7 more)

### Community 125 - "Community 125"
Cohesion: 0.14
Nodes (4): ModelConfig, TaskAdaptor, GetModelConfig(), VideoRequest

### Community 126 - "Community 126"
Cohesion: 0.17
Nodes (14): AliChatRequest, AliEmbeddingRequest, AliImageInput, AliImageParameters, AliImageRequest, AliInput, AliMessage, AliParameters (+6 more)

### Community 127 - "Community 127"
Cohesion: 0.22
Nodes (10): IsIpInCIDRList(), IsPrivateIP(), ParseIP(), isDomainListed(), isIPListed(), isPrivateIP(), parsePortRanges(), ValidateURLWithFetchSetting() (+2 more)

### Community 128 - "Community 128"
Cohesion: 0.17
Nodes (13): ClaudeToolChoice, ClaudeUsage, ProcessTools(), ClaudeCacheCreationUsage, ClaudeMessageSource, ClaudeMetadata, ClaudeServerToolUse, ClaudeWebSearchTool (+5 more)

### Community 129 - "Community 129"
Cohesion: 0.26
Nodes (16): accessCondition, accessPolicy, accessPolicyFailure, compareAny(), containsValue(), evaluateAccessCondition(), evaluateAccessPolicy(), gjsonResultToValue() (+8 more)

### Community 130 - "Community 130"
Cohesion: 0.24
Nodes (16): AccountInfoValue(), clampPercent(), classifyWindowByDuration(), CodexUsageLoader(), CodexUsageView(), formatAccountTypeLabel(), formatDurationSeconds(), formatUnixSeconds() (+8 more)

### Community 131 - "Community 131"
Cohesion: 0.22
Nodes (14): GetContextKeyType(), github.com/nicksnyder/go-i18n/v2/i18n.Localizer, GetLangFromContext(), GetLocalizer(), Init(), IsSupported(), normalizeLang(), ParseAcceptLanguage() (+6 more)

### Community 132 - "Community 132"
Cohesion: 0.22
Nodes (12): IsOpenAITextModel(), github.com/tiktoken-go/tokenizer.Codec, parseAudio(), CountAudioTokenInput(), CountAudioTokenOutput(), CountTextToken(), CountTokenInput(), CountTokenRealtime() (+4 more)

### Community 133 - "Community 133"
Cohesion: 0.20
Nodes (14): AutomaticallyUpdateChannels(), UpdateAllChannelsBalance(), updateAllChannelsBalance(), testAllChannels(), GetSyncableChannels(), GetAllChannels(), GetRootUser(), DisableChannel() (+6 more)

### Community 134 - "Community 134"
Cohesion: 0.22
Nodes (14): GetByOnlyMJId(), newAwsClient(), AcquireAccessToken(), createSignedJWT(), exchangeJwtForAccessToken(), exchangeJwtForAccessTokenWithProxy(), getAccessToken(), Adaptor (+6 more)

### Community 135 - "Community 135"
Cohesion: 0.23
Nodes (13): getTencentSign(), Adaptor, hmacSha256(), parseTencentConfig(), requestOpenAI2Tencent(), sha256hex(), TencentChatRequest, TencentChatResponse (+5 more)

### Community 136 - "Community 136"
Cohesion: 0.25
Nodes (14): apiVersion2domain(), buildXunfeiAuthUrl(), getAPIVersion(), getXunfeiAuthUrl(), requestOpenAI2Xunfei(), responseXunfei2OpenAI(), streamResponseXunfei2OpenAI(), xunfeiHandler() (+6 more)

### Community 137 - "Community 137"
Cohesion: 0.19
Nodes (15): NewStreamStatus(), TestStreamStatus_HasErrors_Empty(), TestStreamStatus_HasErrors_NilSafe(), TestStreamStatus_IsNormalEnd(), TestStreamStatus_IsNormalEnd_NilSafe(), TestStreamStatus_RecordError_Basic(), TestStreamStatus_RecordError_CapAtMax(), TestStreamStatus_RecordError_Concurrent() (+7 more)

### Community 138 - "Community 138"
Cohesion: 0.22
Nodes (12): clampPercent(), DEFAULT_STATUS_CONFIG, formatRemainingMinutes(), getDeploymentsColumns(), getRemainingTheme(), normalizeStatus(), parsePercentValue(), renderInstanceCount() (+4 more)

### Community 139 - "Community 139"
Cohesion: 0.20
Nodes (14): COMPONENT_STYLES, CONFIG, CONTENT_TEXTS, createAvatarContent(), createDefaultAvatar(), getAvatarBackgroundColor(), getAvatarText(), getVendorDisplayName() (+6 more)

### Community 141 - "Community 141"
Cohesion: 0.19
Nodes (13): FormatClaudeResponseInfo(), RequestOpenAI2ClaudeMessage(), TestBuildOpenAIStyleUsageFromClaudeUsage(), TestBuildOpenAIStyleUsageFromClaudeUsageDefaultsAggregateCacheCreationTo5m(), TestBuildOpenAIStyleUsageFromClaudeUsagePreservesCacheCreationRemainder(), TestFormatClaudeResponseInfo_ContentBlockDelta(), TestFormatClaudeResponseInfo_MessageDelta_FullUsage(), TestFormatClaudeResponseInfo_MessageDelta_OnlyOutputTokens() (+5 more)

### Community 142 - "Community 142"
Cohesion: 0.24
Nodes (12): redis.Client, New(), WithCapacity(), WithRate(), WithRequested(), Config, Option, RedisLimiter (+4 more)

### Community 143 - "Community 143"
Cohesion: 0.35
Nodes (14): decodeAPIResponse(), newAuthenticatedContext(), seedToken(), setupTokenControllerTestDB(), TestGetAllTokensMasksKeyInResponse(), TestGetTokenKeyRequiresOwnershipAndReturnsFullKey(), TestGetTokenMasksKeyInResponse(), TestSearchTokensMasksKeyInResponse() (+6 more)

### Community 144 - "Community 144"
Cohesion: 0.16
Nodes (9): DeploymentList, ListDeploymentsOptions, PriceEstimationRequest, UpdateClusterNameRequest, UpdateClusterNameResponse, UpdateDeploymentRequest, UpdateDeploymentResponse, buildQueryParams() (+1 more)

### Community 145 - "Community 145"
Cohesion: 0.22
Nodes (10): CustomCode(), escapeBrackets(), _MarkdownContent(), MarkdownRenderer(), Mermaid(), PreCode(), tryWrapHtmlCode(), MessageContent() (+2 more)

### Community 146 - "Community 146"
Cohesion: 0.30
Nodes (13): renderDescription(), renderLimitedItems(), getModelsColumns(), renderBoundChannels(), renderEndpoints(), renderGroups(), renderModelIconCol(), renderNameRule() (+5 more)

### Community 147 - "Community 147"
Cohesion: 0.18
Nodes (10): PricingContent(), PricingView(), PricingTopSection, createSkeletonRect(), PricingVendorIntroSkeleton, SIZES, SKELETON_STYLES, THEME_COLORS (+2 more)

### Community 148 - "Community 148"
Cohesion: 0.24
Nodes (14): cloneChannelAffinityTemplate(), buildChannelAffinityRulePayload(), CONTEXT_KEY_PRESETS, KEY_SOURCE_TYPES, makeUniqueName(), normalizeKeySource(), normalizeStringList(), parseOptionalObjectJson() (+6 more)

### Community 149 - "Community 149"
Cohesion: 0.19
Nodes (10): AliMediaContent, AliOutput, TaskResult, GetJSONFieldNames(), ImageData, ImageResponse, indexComma(), reflect.Type (+2 more)

### Community 150 - "Community 150"
Cohesion: 0.15
Nodes (3): Adaptor, ClientMode, github.com/aws/aws-sdk-go-v2/service/bedrockruntime.Client

### Community 151 - "Community 151"
Cohesion: 0.21
Nodes (10): AwsClaudeRequest, NovaContent, NovaInferenceConfig, NovaMessage, NovaRequest, Thinking, isNovaModel(), convertToNovaRequest() (+2 more)

### Community 153 - "Community 153"
Cohesion: 0.25
Nodes (10): CleanupOldCacheFiles(), CleanupOldDiskCacheFiles(), CreateDiskCacheFile(), EnsureDiskCacheDir(), GetDiskCacheDir(), GetDiskCacheInfo(), WriteDiskCacheFile(), WriteDiskCacheFileString() (+2 more)

### Community 154 - "Community 154"
Cohesion: 0.20
Nodes (8): IsJsonObject(), MaskEmail(), maskHostForPlainDomain(), maskHostForURL(), maskHostTail(), MaskSensitiveInfo(), StrToMap(), GetModelRegion()

### Community 155 - "Community 155"
Cohesion: 0.16
Nodes (11): MultiKeyMode, AddChannelRequest, UpdateChannelBalance(), CacheGetChannel(), CacheGetChannelInfo(), CacheUpdateChannel(), CacheUpdateChannelStatus(), GetRandomSatisfiedChannel() (+3 more)

### Community 156 - "Community 156"
Cohesion: 0.20
Nodes (13): analyzeError(), { app, BrowserWindow, dialog, Tray, Menu, shell }, checkServerAvailability(), createTray(), createWindow(), fs, getBinaryPath(), http (+5 more)

### Community 157 - "Community 157"
Cohesion: 0.23
Nodes (11): github.com/anknown/ahocorasick.Machine, CheckSensitiveMessages(), CheckSensitiveText(), SensitiveWordContains(), SensitiveWordReplace(), acKey(), AcSearch(), getOrBuildAC() (+3 more)

### Community 158 - "Community 158"
Cohesion: 0.23
Nodes (12): AudioSetting, MiniMaxBaseResp, MiniMaxExtraInfo, MiniMaxTTSData, MiniMaxTTSRequest, MiniMaxTTSResponse, PronunciationDict, StreamOptions (+4 more)

### Community 160 - "Community 160"
Cohesion: 0.20
Nodes (13): OllamaChatMessage, OllamaChatRequest, OllamaDeleteRequest, OllamaEmbeddingResponse, OllamaModel, OllamaModelDetail, OllamaPullRequest, OllamaPullResponse (+5 more)

### Community 162 - "Community 162"
Cohesion: 0.23
Nodes (9): DoDownloadRequest(), DoWorkerRequest(), generateSignature(), SendWebhookNotify(), WebhookPayload, WorkerRequest, GetFetchSetting(), EnableWorker() (+1 more)

### Community 163 - "Community 163"
Cohesion: 0.23
Nodes (11): RiskAcknowledgementModal, RiskMarkdownBlock, collectDisallowedStatusCodeRedirects(), collectInvalidStatusCodeEntries(), collectNewDisallowedStatusCodeRedirects(), NON_REDIRECTABLE_STATUS_CODES, parseStatusCodeKey(), parseStatusCodeMappingTarget() (+3 more)

### Community 164 - "Community 164"
Cohesion: 0.22
Nodes (9): generateMessageID(), getSMTPAuth(), isOutlookServer(), LoginAuth(), SendEmail(), shouldUseSMTPLoginAuth(), outlookAuth, net/smtp.Auth (+1 more)

### Community 165 - "Community 165"
Cohesion: 0.26
Nodes (7): ConfigManager, sync.RWMutex, ConfigToMap(), configToMap(), NewConfigManager(), UpdateConfigFromMap(), updateConfigFromMap()

### Community 166 - "Community 166"
Cohesion: 0.22
Nodes (7): AvailableReplica, AvailableReplicasResponse, HardwareType, Location, LocationsResponse, Client, decodeData()

### Community 167 - "Community 167"
Cohesion: 0.15
Nodes (12): react-app, react-app/jest, eslintConfig, extends, name, prettier, jsxSingleQuote, singleQuote (+4 more)

### Community 169 - "Community 169"
Cohesion: 0.26
Nodes (10): codeThemeStyles, CodeViewer(), escapeHtml(), formatContent(), highlightJson(), isJsonLike(), linkifyHtml(), PERFORMANCE_CONFIG (+2 more)

### Community 170 - "Community 170"
Cohesion: 0.41
Nodes (11): getAACDuration(), getAIFFDuration(), GetAudioDuration(), getFLACDuration(), getM4ADuration(), getMP3Duration(), getOGGDuration(), getOpusDuration() (+3 more)

### Community 171 - "Community 171"
Cohesion: 0.35
Nodes (8): checkWriter(), encode(), writeData(), CustomEvent, stringWrapper, stringWriter, io.Writer, net/http.ResponseWriter

### Community 172 - "Community 172"
Cohesion: 0.32
Nodes (9): GetTopupGroupRatio(), StripeAdaptor, StripePayRequest, genStripeLink(), GetChargedAmount(), getStripeMinTopup(), getStripePayMoney(), RequestStripeAmount() (+1 more)

### Community 173 - "Community 173"
Cohesion: 0.26
Nodes (12): GetRandomInt(), Ability, GetAllEnableAbilities(), GetAllEnableAbilityWithChannels(), GetChannel(), getChannelQuery(), GetGroupEnabledModels(), getPriority() (+4 more)

### Community 174 - "Community 174"
Cohesion: 0.36
Nodes (11): newSeedanceAssetController(), performSeedanceControllerRequest(), TestSeedanceAssetCreateIgnoresClientGroupID(), TestSeedanceAssetGetRedactsGroupID(), TestSeedanceAssetListRedactsGroupID(), TestSeedanceAssetNotOwnedReturns404(), TestSeedanceAuthorizationStatusRedactsGroupID(), TestSeedanceCreateAuthorizationSessionUsesNoClientCallback() (+3 more)

### Community 175 - "Community 175"
Cohesion: 0.17
Nodes (12): mac, category, entitlements, entitlementsInherit, extraResources, gatekeeperAssess, hardenedRuntime, icon (+4 more)

### Community 176 - "Community 176"
Cohesion: 0.24
Nodes (11): regexp.Regexp, applyHeaderOverridePlaceholders(), getHeaderPassthroughRegex(), processHeaderOverride(), shouldSkipPassthroughHeader(), TestProcessHeaderOverride_ChannelTestSkipsClientHeaderPlaceholder(), TestProcessHeaderOverride_ChannelTestSkipsPassthroughRules(), TestProcessHeaderOverride_NonTestKeepsClientHeaderPlaceholder() (+3 more)

### Community 177 - "Community 177"
Cohesion: 0.26
Nodes (5): ContainerLogs, GetLogsOptions, LogEntry, buildLogEndpoint(), Client

### Community 178 - "Community 178"
Cohesion: 0.32
Nodes (10): FormatQuota(), GetTokenByKey(), SettleBilling(), checkAndSendQuotaNotify(), checkAndSendSubscriptionQuotaNotify(), PostConsumeQuota(), PreConsumeTokenQuota(), PreWssConsumeQuota() (+2 more)

### Community 179 - "Community 179"
Cohesion: 0.17
Nodes (12): scripts, build, dev, eslint, eslint:fix, i18n:extract, i18n:lint, i18n:status (+4 more)

### Community 180 - "Community 180"
Cohesion: 0.32
Nodes (5): StepNavigation(), AdminStep(), CompleteStep(), DatabaseStep(), UsageModeStep()

### Community 181 - "Community 181"
Cohesion: 0.30
Nodes (9): colors, getMjLogsColumns(), renderCode(), renderDuration(), renderStatus(), renderTimestamp(), renderType(), MjLogsTable() (+1 more)

### Community 182 - "Community 182"
Cohesion: 0.25
Nodes (10): AliEmbedding, AliEmbeddingResponse, AliError, AliRerankResponse, AliResponse, AliUsage, AliUsage, asyncTaskWait() (+2 more)

### Community 183 - "Community 183"
Cohesion: 0.27
Nodes (10): BaiduAccessToken, BaiduChatRequest, BaiduChatResponse, BaiduChatStreamResponse, BaiduEmbeddingData, BaiduEmbeddingResponse, BaiduMessage, BaiduTokenResponse (+2 more)

### Community 184 - "Community 184"
Cohesion: 0.24
Nodes (10): KlingCameraConfig, KlingCameraControl, KlingImage2VideoRequest, KlingText2VideoRequest, KlingImage2VideoGenerations(), KlingImage2videoTaskId(), KlingText2VideoGenerations(), KlingText2videoTaskId() (+2 more)

### Community 185 - "Community 185"
Cohesion: 0.27
Nodes (10): BaseResp, ErrorInfo, FileObject, QueryTaskRequest, QueryTaskResponse, RetrieveFileResponse, SubjectReference, TaskStatusInfo (+2 more)

### Community 186 - "Community 186"
Cohesion: 0.27
Nodes (7): Container, ContainerEvent, ContainerList, decodeDataWithFlexibleTimes(), decodeWithFlexibleTimes(), normalizeTimeString(), normalizeTimeValues()

### Community 187 - "Community 187"
Cohesion: 0.33
Nodes (10): QuotaData, GetAllQuotaDates(), GetQuotaDataByUserId(), GetQuotaDataByUsername(), GetQuotaDataGroupByUser(), increaseQuotaData(), LogQuotaData(), logQuotaDataCache() (+2 more)

### Community 188 - "Community 188"
Cohesion: 0.18
Nodes (5): IsOidcIdAlreadyTaken(), init(), oidcOAuthResponse, OIDCProvider, oidcUser

### Community 189 - "Community 189"
Cohesion: 0.29
Nodes (8): CreateUserOAuthBinding(), CreateUserOAuthBindingWithTx(), GetBindingCountByProviderId(), GetUserOAuthBinding(), GetUserOAuthBindingsByUserId(), IsProviderUserIdTaken(), UpdateUserOAuthBinding(), UserOAuthBinding

### Community 190 - "Community 190"
Cohesion: 0.36
Nodes (10): multipliers, Provider, EstimateToken(), EstimateTokenByModel(), getMultipliers(), isCJK(), isEmoji(), isLatinOrNumber() (+2 more)

### Community 191 - "Community 191"
Cohesion: 0.27
Nodes (6): PrivacyPolicy, UserAgreement, DocumentRenderer(), isHtmlContent(), isUrl(), sanitizeHtml()

### Community 192 - "Community 192"
Cohesion: 0.27
Nodes (6): PricingPage(), ModelBasicInfo(), ModelEndpoints(), ModelDetailSideSheet(), useModelPricingData(), Pricing()

### Community 193 - "Community 193"
Cohesion: 0.33
Nodes (9): flattenRules(), GroupSpecialUsableRules(), nestRules(), OP_TAG_MAP, parseJSON(), parsePrefix(), serializeGroupSpecialUsable(), toRawKey() (+1 more)

### Community 195 - "Community 195"
Cohesion: 0.33
Nodes (9): CozeChatDetailResponse, CozeChatRequest, CozeChatResponse, CozeChatResponseData, CozeChatUsage, CozeChatV3MessageDetail, CozeEnterMessage, CozeError (+1 more)

### Community 196 - "Community 196"
Cohesion: 0.33
Nodes (8): MiniMaxImageRequest, MiniMaxImageResponse, aspectRatioFromImageRequest(), gcd(), normalizeMiniMaxResponseFormat(), oaiImage2MiniMaxImageRequest(), parseImageSize(), reduceAspectRatio()

### Community 197 - "Community 197"
Cohesion: 0.47
Nodes (9): RecalculateTaskQuota(), RecalculateTaskQuotaByTokens(), RefundTaskQuota(), resolveTokenKey(), taskAdjustFunding(), taskAdjustTokenQuota(), taskBillingOther(), taskIsSubscription() (+1 more)

### Community 198 - "Community 198"
Cohesion: 0.36
Nodes (8): ChatHistory, CohereBilledUnits, CohereMeta, CohereRequest, CohereRerankResponseResult, CohereResponse, CohereResponseResult, CohereTokens

### Community 199 - "Community 199"
Cohesion: 0.31
Nodes (5): ChannelMeta, AwsKeyType, ChannelOtherSettings, ChannelSettings, VertexKeyType

### Community 200 - "Community 200"
Cohesion: 0.28
Nodes (6): ClaudeErrorWithStatusCode, ClaudeErrorWrapper(), ClaudeErrorWrapperLocal(), parseStatusCodeMappingValue(), TaskErrorFromAPIError(), ClaudeError

### Community 201 - "Community 201"
Cohesion: 0.31
Nodes (7): RerankResponseResult, RerankDocument, RerankResponse, SFImageRequest, SFMeta, SFRerankResponse, SFTokens

### Community 202 - "Community 202"
Cohesion: 0.22
Nodes (8): author, description, main, name, repository, type, url, version

### Community 203 - "Community 203"
Cohesion: 0.22
Nodes (9): build, appId, directories, nsis, productName, publish, output, allowToChangeInstallationDirectory (+1 more)

### Community 204 - "Community 204"
Cohesion: 0.31
Nodes (7): strings.Reader, nopReadCloser, ioNopCloser(), TestConvertImageRequest(), TestDoResponseForImageGeneration(), TestGetRequestURLForImageGeneration(), uintPtr()

### Community 205 - "Community 205"
Cohesion: 0.22
Nodes (9): >0.2%, last 1 chrome version, last 1 firefox version, last 1 safari version, not dead, not op_mini all, browserslist, development (+1 more)

### Community 206 - "Community 206"
Cohesion: 0.46
Nodes (7): Client, DefaultHTTPClient, HTTPClient, NewClient(), NewClientWithConfig(), NewDefaultHTTPClient(), NewEnterpriseClient()

### Community 207 - "Community 207"
Cohesion: 0.46
Nodes (7): InputAudioTranscription, RealtimeEvent, RealTimeTool, RealtimeContent, RealtimeItem, RealtimeResponse, RealtimeSession

### Community 208 - "Community 208"
Cohesion: 0.61
Nodes (7): Notify, NewNotify(), NotifyUpstreamModelUpdateWatchers(), NotifyUser(), sendBarkNotify(), sendEmailNotify(), sendGotifyNotify()

### Community 209 - "Community 209"
Cohesion: 0.36
Nodes (6): DecHTTPInFlight(), IncHTTPInFlight(), ObserveHTTPRequest(), RecordAffiliateCommissionCreated(), getMetricsRouteTag(), PrometheusMetrics()

### Community 210 - "Community 210"
Cohesion: 0.50
Nodes (7): ApplyChannelAffinityOverrideTemplate(), buildChannelAffinityTemplateContextForTest(), TestApplyChannelAffinityOverrideTemplate_MergeOperations(), TestApplyChannelAffinityOverrideTemplate_MergeTemplate(), TestApplyChannelAffinityOverrideTemplate_NoTemplate(), TestChannelAffinityHitCodexTemplatePassHeadersEffective(), TestShouldSkipRetryAfterChannelAffinityFailure()

### Community 211 - "Community 211"
Cohesion: 0.46
Nodes (7): calcViolationFeeQuota(), ChargeViolationFeeIfNeeded(), HasCSAMViolationMarker(), IsViolationFeeCode(), NormalizeViolationFeeError(), shouldChargeViolationFee(), WrapAsViolationFeeGrokCSAM()

### Community 212 - "Community 212"
Cohesion: 0.36
Nodes (5): ChatArea(), CustomInputRender(), PlaygroundContext, PlaygroundProvider(), usePlayground()

### Community 213 - "Community 213"
Cohesion: 0.36
Nodes (4): CustomRequestEditor(), ImageUrlInput(), ParameterControl(), SettingsPanel()

### Community 214 - "Community 214"
Cohesion: 0.50
Nodes (7): getPlaygroundApiUrl(), handleApiError(), processIncompleteThinkTags(), processThinkTags(), buildPlaygroundHeaders(), getAccessTokenFromLocalStorage(), useApiRequest()

### Community 215 - "Community 215"
Cohesion: 0.46
Nodes (6): flattenRules(), GroupGroupRatioRules(), nestRules(), parseJSON(), serializeGroupGroupRatio(), uid()

### Community 216 - "Community 216"
Cohesion: 0.43
Nodes (5): WaffoPayMethod, copyDefaultWaffoPayMethods(), GetWaffoPayMethods(), SetWaffoPayMethods(), WaffoPayMethods2JsonString()

### Community 217 - "Community 217"
Cohesion: 0.29
Nodes (7): cross-env, electron, electron-builder, devDependencies, cross-env, electron, electron-builder

### Community 218 - "Community 218"
Cohesion: 0.48
Nodes (6): DifyChatCompletionResponse, DifyChatRequest, DifyChunkChatCompletionResponse, DifyData, DifyFile, DifyMetaData

### Community 219 - "Community 219"
Cohesion: 0.29
Nodes (7): files, icon.png, main.js, preload.js, tray-icon-windows.png, tray-iconTemplate@2x.png, tray-iconTemplate.png

### Community 220 - "Community 220"
Cohesion: 0.29
Nodes (7): linux, category, extraResources, icon, target, AppImage, deb

### Community 221 - "Community 221"
Cohesion: 0.29
Nodes (7): scripts, build, build:linux, build:mac, build:win, dev-app, start-app

### Community 222 - "Community 222"
Cohesion: 0.48
Nodes (6): CameraConfig, CameraControl, DynamicMask, requestPayload, responsePayload, TrajectoryPoint

### Community 223 - "Community 223"
Cohesion: 0.38
Nodes (3): ClaudeSettings, GetClaudeSettings(), normalizeHeaderListValues()

### Community 224 - "Community 224"
Cohesion: 0.52
Nodes (6): PaLMChatMessage, PaLMChatRequest, PaLMChatResponse, PaLMError, PaLMFilter, PaLMPrompt

### Community 225 - "Community 225"
Cohesion: 0.43
Nodes (6): openAIImageData, openAIImagePayload, zhipuImageData, zhipuImageError, zhipuImageRequest, zhipuImageResponse

### Community 226 - "Community 226"
Cohesion: 0.40
Nodes (4): CfAudioResponse, CfRequest, CfSTTResult, convertCf2CompletionsRequest()

### Community 227 - "Community 227"
Cohesion: 0.47
Nodes (4): HmacSha256(), HmacSha256Raw(), Sha1(), Sha1Raw()

### Community 228 - "Community 228"
Cohesion: 0.47
Nodes (4): contains(), findSubstring(), TestValidateRedirectURL(), ValidateRedirectURL()

### Community 229 - "Community 229"
Cohesion: 0.53
Nodes (5): buildCompletionRatioMetaValue(), collectModelNamesFromOptionValue(), GetOptions(), isVisiblePublicKeyOption(), OptionUpdateRequest

### Community 230 - "Community 230"
Cohesion: 0.53
Nodes (6): Setup, boolToString(), GetSetup(), PostSetup(), SetupRequest, RootUserExists()

### Community 231 - "Community 231"
Cohesion: 0.47
Nodes (5): VideoRequest, VideoResponse, VideoTaskError, VideoTaskMetadata, VideoTaskResponse

### Community 232 - "Community 232"
Cohesion: 0.33
Nodes (6): win, extraResources, icon, target, nsis, portable

### Community 233 - "Community 233"
Cohesion: 0.33
Nodes (6): keywords, ai, api, claude, gateway, openai

### Community 234 - "Community 234"
Cohesion: 0.33
Nodes (5): src/**/*, compilerOptions, baseUrl, paths, include

### Community 235 - "Community 235"
Cohesion: 0.40
Nodes (5): TestBuildMessageDeltaPatchUsage(), TestPatchClaudeMessageDeltaUsageDataPreserveUnknownFields(), TestPatchClaudeMessageDeltaUsageDataZeroValueChecks(), patchClaudeMessageDeltaUsageData(), setMessageDeltaUsageInt()

### Community 236 - "Community 236"
Cohesion: 0.53
Nodes (5): ZhipuMessage, ZhipuRequest, ZhipuResponse, ZhipuResponseData, zhipuTokenData

### Community 237 - "Community 237"
Cohesion: 0.40
Nodes (3): CalcOpenRouterCacheCreateTokens(), GroupRatioInfo, PriceData

### Community 238 - "Community 238"
Cohesion: 0.53
Nodes (5): ResolveWaffoPancakeTradeNo(), setupWaffoPancakeTestDB(), TestResolveWaffoPancakeTradeNo_FailsWhenWebhookOrderIDIsUnknown(), TestResolveWaffoPancakeTradeNo_UsesWebhookOrderIDWhenLocalOrderExists(), TestWaffoPancakeCreateSessionResponseParsesDocumentedPayload()

### Community 240 - "Community 240"
Cohesion: 0.47
Nodes (3): CopyTokensModal(), DeleteTokensModal(), TokensActions()

### Community 241 - "Community 241"
Cohesion: 0.60
Nodes (5): ChannelAffinityUsageCacheModal(), formatCachedTokenRate(), formatRate(), formatTokenRate(), hasTextValue()

### Community 242 - "Community 242"
Cohesion: 0.67
Nodes (5): buildRows(), GroupTable(), parseJSON(), serializeGroupTable(), uid()

### Community 244 - "Community 244"
Cohesion: 0.50
Nodes (4): SyncableChannel, TestResult, UpstreamDTO, UpstreamRequest

### Community 245 - "Community 245"
Cohesion: 0.50
Nodes (3): HTTPRequest, HTTPResponse, Client

### Community 246 - "Community 246"
Cohesion: 0.70
Nodes (4): IsChannelEnabledForAnyGroupModel(), IsChannelEnabledForGroupModel(), isChannelEnabledForGroupModelDB(), isChannelIDInList()

### Community 247 - "Community 247"
Cohesion: 0.50
Nodes (3): QwenSettings, GetQwenSettings(), IsSyncImageModel()

### Community 249 - "Community 249"
Cohesion: 0.70
Nodes (4): gcd(), mapOpenAISizeToFlux(), normalizeFluxDimension(), reduceRatio()

### Community 250 - "Community 250"
Cohesion: 0.60
Nodes (4): API_ENDPOINTS, processGroupsData(), processModelsData(), useDataLoader()

### Community 251 - "Community 251"
Cohesion: 0.70
Nodes (4): isNumber(), mergeRanges(), parseHttpStatusCodeRules(), parseToken()

### Community 252 - "Community 252"
Cohesion: 0.80
Nodes (4): AutoGroupList(), parseAutoGroups(), serializeAutoGroups(), uid()

### Community 254 - "Community 254"
Cohesion: 0.67
Nodes (3): AudioResponse, Segment, WhisperVerboseJSONResponse

### Community 255 - "Community 255"
Cohesion: 0.67
Nodes (3): EmbeddingResponse, EmbeddingOptions, EmbeddingResponseItem

### Community 259 - "Community 259"
Cohesion: 0.67
Nodes (3): FileUploadResponse, PredictionError, PredictionResponse

### Community 261 - "Community 261"
Cohesion: 0.67
Nodes (3): testing.M, TestMain(), TestMain()

## Knowledge Gaps
- **393 isolated node(s):** `time_test.sh script`, `Config`, `ChannelSpecialBase`, `OpenAISubscriptionResponse`, `OpenAIUsageDailyCost` (+388 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1011 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **48 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `RelayInfo` connect `Community 12` to `Community 26`, `Community 3`, `Community 199`, `Community 59`, `Community 43`, `Community 237`, `Community 207`, `Community 118`, `Community 119`, `Community 154`, `Community 91`, `Community 62`?**
  _High betweenness centrality (0.002) - this node is a cross-community bridge._
- **Why does `User` connect `Community 15` to `Community 98`, `Community 133`, `Community 230`, `Community 27`, `Community 41`, `Community 10`, `Community 42`, `Community 111`, `Community 47`, `Community 87`, `Community 58`, `Community 59`, `Community 188`, `Community 61`?**
  _High betweenness centrality (0.001) - this node is a cross-community bridge._
- **Why does `RecalculateTaskQuota()` connect `Community 197` to `Community 66`, `Community 3`, `Community 100`, `Community 67`, `Community 10`, `Community 78`, `Community 47`?**
  _High betweenness centrality (0.001) - this node is a cross-community bridge._
- **What connects `time_test.sh script`, `Config`, `ChannelSpecialBase` to the rest of the system?**
  _393 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.03467240554758489 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.024685883222468587 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.0365296803652968 - nodes in this community are weakly interconnected._