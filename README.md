Last updated: 2026-12-06

# مكتبة nemo_fabric_runtime للغة APL

مكتبة nemo_fabric للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nemo_fabric`.

## التثبيت

```
عمار مكتبة تحميل nemo_fabric_runtime
```

أو من داخل مشروعك:

```apl
استورد nemo_fabric
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nemo_fabric`، فلازم تكون متسطبة:

```
pip install nemo-fabric-runtime
```

## الكلمات اللي بتضيفها

**235 عنصراً عربياً** (الدوال: 204، الثوابت: 31).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نيمو_فابريك_أنواع_ادابتير_معلومات` | `nemo_fabric.types.AdapterInfo` | دالة |
| `نيمو_فابريك_أنواع_ارتيفاكت_ريف` | `nemo_fabric.types.ArtifactRef` | دالة |
| `نيمو_فابريك_أنواع_ارتيفاكت_مانيفيست` | `nemo_fabric.types.ArtifactManifest` | دالة |
| `نيمو_فابريك_أنواع_تيليميتري_ريف` | `nemo_fabric.types.TelemetryRef` | دالة |
| `نيمو_فابريك_أنواع_جاوج_سوماري` | `nemo_fabric.types.GaugeSummary` | دالة |
| `نيمو_فابريك_أنواع_خطأ_معلومات` | `nemo_fabric.types.ErrorInfo` | دالة |
| `نيمو_فابريك_أنواع_دوكتور_تشيك` | `nemo_fabric.types.DoctorCheck` | دالة |
| `نيمو_فابريك_أنواع_دوكتور_ريبورت` | `nemo_fabric.types.DoctorReport` | دالة |
| `نيمو_فابريك_أنواع_رونتيم_ريساورك_سنابشوت` | `nemo_fabric.types.RuntimeResourceSnapshot` | دالة |
| `نيمو_فابريك_أنواع_رونتيم_ستاتوس_ريبورت` | `nemo_fabric.types.RuntimeStatusReport` | دالة |
| `نيمو_فابريك_أنواع_رونتيم_كابابيليتيس` | `nemo_fabric.types.RuntimeCapabilities` | دالة |
| `نيمو_فابريك_أنواع_رونتيم_هاندل` | `nemo_fabric.types.RuntimeHandle` | دالة |
| `نيمو_فابريك_أنواع_ريساورك_وبسيرفاتيون` | `nemo_fabric.types.ResourceObservation` | دالة |
| `نيمو_فابريك_أنواع_سوفتوار_ينتري` | `nemo_fabric.types.SoftwareEntry` | دالة |
| `نيمو_فابريك_أنواع_سوفتوار_ينفيرونمينت` | `nemo_fabric.types.SoftwareEnvironment` | دالة |
| `نيمو_فابريك_أنواع_سوفتوار_ينفيرونمينت_إلى_مابينج` | `nemo_fabric.types.SoftwareEnvironment.to_mapping` | دالة |
| `نيمو_فابريك_أنواع_سيرفيك_ريفيرينك` | `nemo_fabric.types.ServiceReference` | دالة |
| `نيمو_فابريك_أنواع_سيرفيك_هاندل` | `nemo_fabric.types.ServiceHandle` | دالة |
| `نيمو_فابريك_أنواع_سيسيون_ريف` | `nemo_fabric.types.SessionRef` | دالة |
| `نيمو_فابريك_أنواع_شغّل_اوتبوت` | `nemo_fabric.types.RunOutput` | دالة |
| `نيمو_فابريك_أنواع_شغّل_بلان` | `nemo_fabric.types.RunPlan` | دالة |
| `نيمو_فابريك_أنواع_شغّل_نتيجة` | `nemo_fabric.types.RunResult` | دالة |
| `نيمو_فابريك_أنواع_شغّل_وساج` | `nemo_fabric.types.RunUsage` | دالة |
| `نيمو_فابريك_أنواع_عينة_سوماري` | `nemo_fabric.types.SampleSummary` | دالة |
| `نيمو_فابريك_أنواع_فابريك_مابينج` | `nemo_fabric.types.FabricMapping` | دالة |
| `نيمو_فابريك_أنواع_فابريك_مابينج_إلى_قاموس` | `nemo_fabric.types.FabricMapping.to_dict` | دالة |
| `نيمو_فابريك_أنواع_فابريك_مابينج_إلى_مابينج` | `nemo_fabric.types.FabricMapping.to_mapping` | دالة |
| `نيمو_فابريك_أنواع_فابريك_مابينج_فروم_مابينج` | `nemo_fabric.types.FabricMapping.from_mapping` | دالة |
| `نيمو_فابريك_أنواع_فابريك_يفينت` | `nemo_fabric.types.FabricEvent` | دالة |
| `نيمو_فابريك_أنواع_فيرسيون_وبسيرفاتيون` | `nemo_fabric.types.VersionObservation` | دالة |
| `نيمو_فابريك_أنواع_فيرسيون_وبسيرفاتيون_إلى_مابينج` | `nemo_fabric.types.VersionObservation.to_mapping` | دالة |
| `نيمو_فابريك_أنواع_كجراوب_إحصاءات` | `nemo_fabric.types.CgroupStats` | دالة |
| `نيمو_فابريك_أنواع_كجراوب_سنابشوت` | `nemo_fabric.types.CgroupSnapshot` | دالة |
| `نيمو_فابريك_أنواع_كجراوب_وبسيرفاتيون` | `nemo_fabric.types.CgroupObservation` | دالة |
| `نيمو_فابريك_أنواع_ميسوريمينت` | `nemo_fabric.types.Measurement` | دالة |
| `نيمو_فابريك_أنواع_يكسيكوتيون_يفيدينك` | `nemo_fabric.types.ExecutionEvidence` | دالة |
| `نيمو_فابريك_أنواع_يكسيكوتيون_يفيدينك_إلى_مابينج` | `nemo_fabric.types.ExecutionEvidence.to_mapping` | دالة |
| `نيمو_فابريك_أنواع_يكسيكوتيون_يفيدينك_فروم_مابينج` | `nemo_fabric.types.ExecutionEvidence.from_mapping` | دالة |
| `نيمو_فابريك_أنواع_ينفوكاتيون_سيستيم_إحصاءات` | `nemo_fabric.types.InvocationSystemStats` | دالة |
| `نيمو_فابريك_أنواع_ينفيرونمينت_ريفيرينك` | `nemo_fabric.types.EnvironmentReference` | دالة |
| `نيمو_فابريك_أنواع_ينفيرونمينت_هاندل` | `nemo_fabric.types.EnvironmentHandle` | دالة |
| `نيمو_فابريك_بروفينانك_سدك_سنابشوت` | `nemo_fabric.provenance.sdk_snapshot` | دالة |
| `نيمو_فابريك_بروفينانك_ويث_سنابشوت` | `nemo_fabric.provenance.with_snapshot` | دالة |
| `نيمو_فابريك_تشيك_تشيك_ريبورت` | `nemo_fabric.check.CheckReport` | دالة |
| `نيمو_فابريك_تشيك_تشيك_ريكويست` | `nemo_fabric.check.CheckRequest` | دالة |
| `نيمو_فابريك_تشيك_تشيك_ريكويست_إلى_مابينج` | `nemo_fabric.check.CheckRequest.to_mapping` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم` | `nemo_fabric.runtime.Runtime` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_إيقاف` | `nemo_fabric.runtime.Runtime.stop` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_ريساورك_سنابشوت` | `nemo_fabric.runtime.Runtime.resource_snapshot` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_ستاتوس` | `nemo_fabric.runtime.RuntimeStatus` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_ينفوك` | `nemo_fabric.runtime.Runtime.invoke` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_ينفوك_تدفق` | `nemo_fabric.runtime.Runtime.invoke_stream` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_ينفوك_وبيني_تدفق` | `nemo_fabric.runtime.Runtime.invoke_openai_stream` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_بروتوكول_خطأ` | `nemo_fabric.runtime_server.protocol.ProtocolError` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ديكود_جسون` | `nemo_fabric.runtime_server.protocol.decode_json` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ديكود_وبجيكت` | `nemo_fabric.runtime_server.protocol.decode_object` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ريسبونس_ترانسبورت_حد` | `nemo_fabric.runtime_server.protocol.response_transport_limit` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_فاليدات_ريسبونس` | `nemo_fabric.runtime_server.protocol.validate_response` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_فاليدات_ريكويست` | `nemo_fabric.runtime_server.protocol.validate_request` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_مهلة_ديتيلس` | `nemo_fabric.runtime_server.protocol.timeout_details` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ينفيلوب` | `nemo_fabric.runtime_server.protocol.envelope` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ينكود_ريسبونس` | `nemo_fabric.runtime_server.protocol.encode_response` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ينكود_ريكويست` | `nemo_fabric.runtime_server.protocol.encode_request` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_اقرأ_ميساج` | `nemo_fabric.runtime_server.transport.read_message` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_سيرف` | `nemo_fabric.runtime_server.transport.serve` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_كلينت` | `nemo_fabric.runtime_server.transport.client` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_حالة_رونتيم_سيرفير` | `nemo_fabric.runtime_server.state.RuntimeServer` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_حالة_رونتيم_سيرفير_ريسبونس_حد_بايتات` | `nemo_fabric.runtime_server.state.RuntimeServer.response_limit_bytes` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_حالة_رونتيم_سيرفير_شوتدون` | `nemo_fabric.runtime_server.state.RuntimeServer.shutdown` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_حالة_رونتيم_سيرفير_هاندل` | `nemo_fabric.runtime_server.state.RuntimeServer.handle` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_حالة_ونيد_رونتيم` | `nemo_fabric.runtime_server.state.OwnedRuntime` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_اقرأ_ينبوت` | `nemo_fabric.runtime_server.cli.read_input` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_بارس_كوماند` | `nemo_fabric.runtime_server.cli.parse_command` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_مين` | `nemo_fabric.runtime_server.cli.main` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_تشيك_ريسبونس` | `nemo_fabric.runtime_server.health.check_response` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_رونتيم_ريبورت` | `nemo_fabric.runtime_server.health.runtime_report` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_سيرفير_ريبورت` | `nemo_fabric.runtime_server.health.server_report` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_فاليدات_تشيك_ريسبونس` | `nemo_fabric.runtime_server.health.validate_check_response` | دالة |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_فاليدات_سيرفير_ريسبونس` | `nemo_fabric.runtime_server.health.validate_server_response` | دالة |
| `نيمو_فابريك_ستريمينج_ينفوك_تدفق` | `nemo_fabric.streaming.InvokeStream` | دالة |
| `نيمو_فابريك_ستريمينج_ينفوك_تدفق_اكلوس` | `nemo_fabric.streaming.InvokeStream.aclose` | دالة |
| `نيمو_فابريك_ستريمينج_ينفوك_تدفق_نتيجة` | `nemo_fabric.streaming.InvokeStream.result` | دالة |
| `نيمو_فابريك_سيرفيك_سيرفيك` | `nemo_fabric.service.Service` | دالة |
| `نيمو_فابريك_سيرفيك_سيرفيك_ريليس` | `nemo_fabric.service.Service.release` | دالة |
| `نيمو_فابريك_سيرفيك_سيرفيك_ستاتوس` | `nemo_fabric.service.ServiceStatus` | دالة |
| `نيمو_فابريك_كابابيليتيس_ادابتير_كابابيليتي_بروفيل` | `nemo_fabric.capabilities.AdapterCapabilityProfile` | دالة |
| `نيمو_فابريك_كابابيليتيس_ادابتير_كومباتيبيليتي_يسوي` | `nemo_fabric.capabilities.AdapterCompatibilityIssue` | دالة |
| `نيمو_فابريك_كابابيليتيس_ادابتير_ينسبيكتيون` | `nemo_fabric.capabilities.AdapterInspection` | دالة |
| `نيمو_فابريك_كابابيليتيس_ينسبيكت_ادابتير` | `nemo_fabric.capabilities.inspect_adapter` | دالة |
| `نيمو_فابريك_كلينت_فابريك` | `nemo_fabric.client.Fabric` | دالة |
| `نيمو_فابريك_كلينت_فابريك_اتاتش_سيرفيك` | `nemo_fabric.client.Fabric.attach_service` | دالة |
| `نيمو_فابريك_كلينت_فابريك_اتاتش_ينفيرونمينت` | `nemo_fabric.client.Fabric.attach_environment` | دالة |
| `نيمو_فابريك_كلينت_فابريك_بدء_رونتيم` | `nemo_fabric.client.Fabric.start_runtime` | دالة |
| `نيمو_فابريك_كلينت_فابريك_بدء_رونتيم_ين` | `nemo_fabric.client.Fabric.start_runtime_in` | دالة |
| `نيمو_فابريك_كلينت_فابريك_بريبار_سيرفيك` | `nemo_fabric.client.Fabric.prepare_service` | دالة |
| `نيمو_فابريك_كلينت_فابريك_بريبار_ينفيرونمينت` | `nemo_fabric.client.Fabric.prepare_environment` | دالة |
| `نيمو_فابريك_كلينت_فابريك_بلان` | `nemo_fabric.client.Fabric.plan` | دالة |
| `نيمو_فابريك_كلينت_فابريك_تشيك` | `nemo_fabric.client.Fabric.check` | دالة |
| `نيمو_فابريك_كلينت_فابريك_دوكتور` | `nemo_fabric.client.Fabric.doctor` | دالة |
| `نيمو_فابريك_كلينت_فابريك_رونتيم_ستاتوس` | `nemo_fabric.client.Fabric.runtime_status` | دالة |
| `نيمو_فابريك_كلينت_فابريك_ريليس_ينفيرونمينت` | `nemo_fabric.client.Fabric.release_environment` | دالة |
| `نيمو_فابريك_كلينت_فابريك_شغّل` | `nemo_fabric.client.Fabric.run` | دالة |
| `نيمو_فابريك_كلينت_فابريك_ينفوكاتيون_نتيجة` | `nemo_fabric.client.Fabric.invocation_result` | دالة |
| `نيمو_فابريك_موديلس_بروفينانك_إعداد` | `nemo_fabric.models.ProvenanceConfig` | دالة |
| `نيمو_فابريك_موديلس_بوندليد_سكيلس` | `nemo_fabric.models.BundledSkills` | دالة |
| `نيمو_فابريك_موديلس_بوندليد_سكيلس_إلى_مابينج` | `nemo_fabric.models.BundledSkills.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_تول_ديفينيتيون_إعداد` | `nemo_fabric.models.ToolDefinitionConfig` | دالة |
| `نيمو_فابريك_موديلس_تولس_إعداد` | `nemo_fabric.models.ToolsConfig` | دالة |
| `نيمو_فابريك_موديلس_تولس_إعداد_أضف_ديفينيتيون` | `nemo_fabric.models.ToolsConfig.add_definition` | دالة |
| `نيمو_فابريك_موديلس_تولس_إعداد_إلى_مابينج` | `nemo_fabric.models.ToolsConfig.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_تولس_إعداد_احذف_ديفينيتيون` | `nemo_fabric.models.ToolsConfig.remove_definition` | دالة |
| `نيمو_فابريك_موديلس_تيليميتري_إعداد` | `nemo_fabric.models.TelemetryConfig` | دالة |
| `نيمو_فابريك_موديلس_تيليميتري_إعداد_احذف_بروفيدير` | `nemo_fabric.models.TelemetryConfig.remove_provider` | دالة |
| `نيمو_فابريك_موديلس_تيليميتري_إعداد_ينابل_ريلي` | `nemo_fabric.models.TelemetryConfig.enable_relay` | دالة |
| `نيمو_فابريك_موديلس_تيليميتري_إعداد_ينابل_ناتيف` | `nemo_fabric.models.TelemetryConfig.enable_native` | دالة |
| `نيمو_فابريك_موديلس_تيليميتري_بروفيدير_إعداد` | `nemo_fabric.models.TelemetryProviderConfig` | دالة |
| `نيمو_فابريك_موديلس_ديسكوفيري_إعداد` | `nemo_fabric.models.DiscoveryConfig` | دالة |
| `نيمو_فابريك_موديلس_رونتيم_إعداد` | `nemo_fabric.models.RuntimeConfig` | دالة |
| `نيمو_فابريك_موديلس_ريسبونس_ليميتس` | `nemo_fabric.models.ResponseLimits` | دالة |
| `نيمو_فابريك_موديلس_ريلي_S_3_ستوراج_إعداد` | `nemo_fabric.models.RelayS3StorageConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_إعداد` | `nemo_fabric.models.RelayConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_إعداد_بوليسي` | `nemo_fabric.models.RelayConfigPolicy` | دالة |
| `نيمو_فابريك_موديلس_ريلي_اتوف_إعداد` | `nemo_fabric.models.RelayAtofConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_اتوف_تدفق_سينك_إعداد` | `nemo_fabric.models.RelayAtofStreamSinkConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_اتوف_ملف_سينك_إعداد` | `nemo_fabric.models.RelayAtofFileSinkConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_اتيف_إعداد` | `nemo_fabric.models.RelayAtifConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_افتح_تيليميتري_إعداد` | `nemo_fabric.models.RelayOpenTelemetryConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_افتح_تيليميتري_يندبوينت_إعداد` | `nemo_fabric.models.RelayOpenTelemetryEndpointConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_كومبونينت_إعداد` | `nemo_fabric.models.RelayComponentConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_هتب_ستوراج_إعداد` | `nemo_fabric.models.RelayHttpStorageConfig` | دالة |
| `نيمو_فابريك_موديلس_ريلي_وبسيرفابيليتي_إعداد` | `nemo_fabric.models.RelayObservabilityConfig` | دالة |
| `نيمو_فابريك_موديلس_سكيل_إعداد` | `nemo_fabric.models.SkillConfig` | دالة |
| `نيمو_فابريك_موديلس_سكيل_إعداد_أضف_مسار` | `nemo_fabric.models.SkillConfig.add_path` | دالة |
| `نيمو_فابريك_موديلس_سكيل_إعداد_إلى_مابينج` | `nemo_fabric.models.SkillConfig.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_سكيل_إعداد_احذف_مسار` | `nemo_fabric.models.SkillConfig.remove_path` | دالة |
| `نيمو_فابريك_موديلس_سكيل_ديريكتوري` | `nemo_fabric.models.SkillDirectory` | دالة |
| `نيمو_فابريك_موديلس_سيستيم_إحصاءات_إعداد` | `nemo_fabric.models.SystemStatsConfig` | دالة |
| `نيمو_فابريك_موديلس_سيستيم_إحصاءات_سامبلينج_إعداد` | `nemo_fabric.models.SystemStatsSamplingConfig` | دالة |
| `نيمو_فابريك_موديلس_شغّل_ريكويست` | `nemo_fabric.models.RunRequest` | دالة |
| `نيمو_فابريك_موديلس_شغّل_ريكويست_إلى_مابينج` | `nemo_fabric.models.RunRequest.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_فابريك_أساس_موديل` | `nemo_fabric.models.FabricBaseModel` | دالة |
| `نيمو_فابريك_موديلس_فابريك_أساس_موديل_إلى_مابينج` | `nemo_fabric.models.FabricBaseModel.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_فابريك_أساس_موديل_فروم_مابينج` | `nemo_fabric.models.FabricBaseModel.from_mapping` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد` | `nemo_fabric.models.FabricConfig` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_أضف_تول_ديفينيتيون` | `nemo_fabric.models.FabricConfig.add_tool_definition` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_أضف_سكيل_مسار` | `nemo_fabric.models.FabricConfig.add_skill_path` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_أضف_مكب_سيرفير` | `nemo_fabric.models.FabricConfig.add_mcp_server` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_إلى_مابينج` | `nemo_fabric.models.FabricConfig.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_احذف_تول_ديفينيتيون` | `nemo_fabric.models.FabricConfig.remove_tool_definition` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_احذف_سكيل_مسار` | `nemo_fabric.models.FabricConfig.remove_skill_path` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_احذف_مكب_سيرفير` | `nemo_fabric.models.FabricConfig.remove_mcp_server` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_بلوك_تولس` | `nemo_fabric.models.FabricConfig.block_tools` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_فروم_مابينج` | `nemo_fabric.models.FabricConfig.from_mapping` | دالة |
| `نيمو_فابريك_موديلس_فابريك_إعداد_ينابل_ريلي` | `nemo_fabric.models.FabricConfig.enable_relay` | دالة |
| `نيمو_فابريك_موديلس_مكب_إعداد` | `nemo_fabric.models.McpConfig` | دالة |
| `نيمو_فابريك_موديلس_مكب_إعداد_أضف_سيرفير` | `nemo_fabric.models.McpConfig.add_server` | دالة |
| `نيمو_فابريك_موديلس_مكب_إعداد_احذف_سيرفير` | `nemo_fabric.models.McpConfig.remove_server` | دالة |
| `نيمو_فابريك_موديلس_مكب_اوثينتيكاتيون_إعداد` | `nemo_fabric.models.McpAuthenticationConfig` | دالة |
| `نيمو_فابريك_موديلس_مكب_سيرفير_إعداد` | `nemo_fabric.models.McpServerConfig` | دالة |
| `نيمو_فابريك_موديلس_مكب_سيرفير_إعداد_إلى_مابينج` | `nemo_fabric.models.McpServerConfig.to_mapping` | دالة |
| `نيمو_فابريك_موديلس_موديل_إعداد` | `nemo_fabric.models.ModelConfig` | دالة |
| `نيمو_فابريك_موديلس_ميتاداتا_إعداد` | `nemo_fabric.models.MetadataConfig` | دالة |
| `نيمو_فابريك_موديلس_هارنيس_إعداد` | `nemo_fabric.models.HarnessConfig` | دالة |
| `نيمو_فابريك_موديلس_وركفلو_إعداد` | `nemo_fabric.models.WorkflowConfig` | دالة |
| `نيمو_فابريك_موديلس_ينستروكتيون_إعداد` | `nemo_fabric.models.InstructionConfig` | دالة |
| `نيمو_فابريك_موديلس_ينستروكتيونس_إعداد` | `nemo_fabric.models.InstructionsConfig` | دالة |
| `نيمو_فابريك_موديلس_ينفيرونمينت_إعداد` | `nemo_fabric.models.EnvironmentConfig` | دالة |
| `نيمو_فابريك_وبيني_ستريمينج_افتح_AI_ينفوك_تدفق` | `nemo_fabric.openai_streaming.OpenAIInvokeStream` | دالة |
| `نيمو_فابريك_وبيني_ستريمينج_افتح_AI_ينفوك_تدفق_اكلوس` | `nemo_fabric.openai_streaming.OpenAIInvokeStream.aclose` | دالة |
| `نيمو_فابريك_وبيني_ستريمينج_افتح_AI_ينفوك_تدفق_نتيجة` | `nemo_fabric.openai_streaming.OpenAIInvokeStream.result` | دالة |
| `نيمو_فابريك_يرورس_ريساورك_وبسيرفاتيون_ونافيلابل_خطأ` | `nemo_fabric.errors.ResourceObservationUnavailableError` | دالة |
| `نيمو_فابريك_يرورس_ريساورك_وبسيرفاتيون_ونسوبورتيد_خطأ` | `nemo_fabric.errors.ResourceObservationUnsupportedError` | دالة |
| `نيمو_فابريك_يرورس_فابريك_إعداد_خطأ` | `nemo_fabric.errors.FabricConfigError` | دالة |
| `نيمو_فابريك_يرورس_فابريك_حالة_خطأ` | `nemo_fabric.errors.FabricStateError` | دالة |
| `نيمو_فابريك_يرورس_فابريك_خطأ` | `nemo_fabric.errors.FabricError` | دالة |
| `نيمو_فابريك_يرورس_فابريك_رونتيم_خطأ` | `nemo_fabric.errors.FabricRuntimeError` | دالة |
| `نيمو_فابريك_يرورس_فابريك_كابابيليتي_خطأ` | `nemo_fabric.errors.FabricCapabilityError` | دالة |
| `نيمو_فابريك_يرورس_فابريك_ناتيف_ونافيلابل_خطأ` | `nemo_fabric.errors.FabricNativeUnavailableError` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_تيليميتري_بوبليش_تيليميتري_يفيدينك` | `nemo_fabric.integrations.harbor.telemetry.publish_telemetry_evidence` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_تيليميتري_تيليميتري_فاليداتيون_خطأ` | `nemo_fabric.integrations.harbor.telemetry.TelemetryValidationError` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_تيليميتري_فاليدات_تيليميتري` | `nemo_fabric.integrations.harbor.telemetry.validate_telemetry` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_رونير_شغّل` | `nemo_fabric.integrations.harbor.runner.run` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_رونير_مين` | `nemo_fabric.integrations.harbor.runner.main` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_بوبولات_كونتيكست_فروم_تراجيكتوري` | `nemo_fabric.integrations.harbor.fabric_agent.populate_context_from_trajectory` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_بوبولات_كونتيكست_فروم_تيليميتري_سوماري` | `nemo_fabric.integrations.harbor.fabric_agent.populate_context_from_telemetry_summary` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_بوبولات_كونتيكست_فروم_نتيجة` | `nemo_fabric.integrations.harbor.fabric_agent.populate_context_from_result` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_بويلد_هاربور_إعداد` | `nemo_fabric.integrations.harbor.fabric_agent.build_harbor_config` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_ريس_شغّل_فيلور` | `nemo_fabric.integrations.harbor.fabric_agent.raise_run_failure` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_فابريك_اجينت` | `nemo_fabric.integrations.harbor.fabric_agent.FabricAgent` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_فابريك_اجينت_اسم` | `nemo_fabric.integrations.harbor.fabric_agent.FabricAgent.name` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_فابريك_رونير_كوماند` | `nemo_fabric.integrations.harbor.fabric_agent.fabric_runner_command` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_فابريك_ينستال_كوماند` | `nemo_fabric.integrations.harbor.fabric_agent.fabric_install_command` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_موديل_بروفيدير` | `nemo_fabric.integrations.harbor.fabric_agent.model_provider` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_ينسور_سوكسيس` | `nemo_fabric.integrations.harbor.fabric_agent.ensure_success` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فيلور_فيلور_يفيدينك` | `nemo_fabric.integrations.harbor.failure.failure_evidence` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_رونير_خطأ` | `nemo_fabric.integrations.harbor.models.FabricRunnerError` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_رونير_فيلور` | `nemo_fabric.integrations.harbor.models.FabricRunnerFailure` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_رونير_فيلور_ريتين_فاليد_يفيدينك` | `nemo_fabric.integrations.harbor.models.FabricRunnerFailure.retain_valid_evidence` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_شغّل_بيلود` | `nemo_fabric.integrations.harbor.models.FabricRunPayload` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_شغّل_بيلود_فاليدات_ينف_ناميس` | `nemo_fabric.integrations.harbor.models.FabricRunPayload.validate_env_names` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_فيلور_يفيدينك` | `nemo_fabric.integrations.harbor.models.FabricFailureEvidence` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_فابريك_فيلور_يفيدينك_فاليدات_وبسيرفاتيونس` | `nemo_fabric.integrations.harbor.models.FabricFailureEvidence.validate_observations` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_هاربور_مكب_سيرفير` | `nemo_fabric.integrations.harbor.models.HarborMcpServer` | دالة |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_موديلس_هاربور_مكب_سيرفير_فاليدات_تارجيت` | `nemo_fabric.integrations.harbor.models.HarborMcpServer.validate_target` | دالة |
| `نيمو_فابريك_رونتيم_رونتيم_ستاتوس_اكتيف` | `nemo_fabric.runtime.RuntimeStatus.ACTIVE` | ثابت |
| `نيمو_فابريك_رونتيم_رونتيم_ستاتوس_ستوبيد` | `nemo_fabric.runtime.RuntimeStatus.STOPPED` | ثابت |
| `نيمو_فابريك_رونتيم_رونتيم_ستاتوس_فيليد` | `nemo_fabric.runtime.RuntimeStatus.FAILED` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_CALL_ثوانٍ` | `nemo_fabric.runtime_server.protocol.CALL_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_READ_ثوانٍ` | `nemo_fabric.runtime_server.protocol.READ_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ريسبونس_LIMIT` | `nemo_fabric.runtime_server.protocol.RESPONSE_LIMIT` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ريكويست_LIMIT` | `nemo_fabric.runtime_server.protocol.REQUEST_LIMIT` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_سوكيت_PATH` | `nemo_fabric.runtime_server.protocol.SOCKET_PATH` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_شوتدون_ثوانٍ` | `nemo_fabric.runtime_server.protocol.SHUTDOWN_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_بروتوكول_ينتيرفاك_فيرسيون` | `nemo_fabric.runtime_server.protocol.INTERFACE_VERSION` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_CALL_ثوانٍ` | `nemo_fabric.runtime_server.transport.CALL_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_CHECK_ثوانٍ` | `nemo_fabric.runtime_server.transport.CHECK_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_READ_ثوانٍ` | `nemo_fabric.runtime_server.transport.READ_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_ريسبونس_LIMIT` | `nemo_fabric.runtime_server.transport.RESPONSE_LIMIT` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_ريكويست_LIMIT` | `nemo_fabric.runtime_server.transport.REQUEST_LIMIT` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_سوكيت_PATH` | `nemo_fabric.runtime_server.transport.SOCKET_PATH` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_ترانسبورت_شوتدون_ثوانٍ` | `nemo_fabric.runtime_server.transport.SHUTDOWN_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_حالة_MAX_ستوبيد_رونتيم_ريكوردس` | `nemo_fabric.runtime_server.state.MAX_STOPPED_RUNTIME_RECORDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_READ_ثوانٍ` | `nemo_fabric.runtime_server.cli.READ_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_ريكويست_LIMIT` | `nemo_fabric.runtime_server.cli.REQUEST_LIMIT` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_سوكيت_PATH` | `nemo_fabric.runtime_server.cli.SOCKET_PATH` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_كلي_ينتيرفاك_فيرسيون` | `nemo_fabric.runtime_server.cli.INTERFACE_VERSION` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_CHECK_ثوانٍ` | `nemo_fabric.runtime_server.health.CHECK_SECONDS` | ثابت |
| `نيمو_فابريك_رونتيم_سيرفير_هيلث_ستشيما_فيرسيون` | `nemo_fabric.runtime_server.health.SCHEMA_VERSION` | ثابت |
| `نيمو_فابريك_سيرفيك_سيرفيك_ستاتوس_اكتيف` | `nemo_fabric.service.ServiceStatus.ACTIVE` | ثابت |
| `نيمو_فابريك_سيرفيك_سيرفيك_ستاتوس_ريليسيد` | `nemo_fabric.service.ServiceStatus.RELEASED` | ثابت |
| `نيمو_فابريك_سيرفيك_سيرفيك_ستاتوس_ريليسينج` | `nemo_fabric.service.ServiceStatus.RELEASING` | ثابت |
| `نيمو_فابريك_سيرفيك_سيرفيك_ستاتوس_فيليد` | `nemo_fabric.service.ServiceStatus.FAILED` | ثابت |
| `نيمو_فابريك_يرورس_TYPE_تشيكينج` | `nemo_fabric.errors.TYPE_CHECKING` | ثابت |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_هاربور_ارتيفاكت_ROOT` | `nemo_fabric.integrations.harbor.fabric_agent.HARBOR_ARTIFACT_ROOT` | ثابت |
| `نيمو_فابريك_ينتيجراتيونس_هاربور_فابريك_اجينت_هاربور_افتراضي_وركسباك` | `nemo_fabric.integrations.harbor.fabric_agent.HARBOR_DEFAULT_WORKSPACE` | ثابت |
