# مكتبة graph_context للغة APL

مكتبة graph_context للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `graph_context`.

## التثبيت

```
عمار مكتبة تحميل graph_context
```

أو من داخل مشروعك:

```apl
استورد graph_context
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `graph_context`، فلازم تكون متسطبة:

```
pip install graph-context
```

## الكلمات اللي بتضيفها

**229 عنصراً عربياً** (الدوال: 188، الثوابت: 41).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_بروبيرتي_قيمة` | `graph_context.types.validators.validate_property_value` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_بولين` | `graph_context.types.validators.validate_boolean` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_تاريخ_ووقت` | `graph_context.types.validators.validate_datetime` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_رقم` | `graph_context.types.validators.validate_number` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_قائمة` | `graph_context.types.validators.validate_list` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_قاموس` | `graph_context.types.validators.validate_dict` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_نص` | `graph_context.types.validators.validate_string` | دالة |
| `جراف_كونتيكست_أنواع_فاليداتورس_فاليدات_ويد` | `graph_context.types.validators.validate_uuid` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_ديفينيتيون` | `graph_context.types.type_base.PropertyDefinition` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع` | `graph_context.types.type_base.PropertyType` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_ترافيرسال_ديريكتيون` | `graph_context.types.type_base.TraversalDirection` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_ترافيرسال_سبيك` | `graph_context.types.type_base.TraversalSpec` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_ريلاتيون` | `graph_context.types.type_base.Relation` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_ريلاتيون_نوع` | `graph_context.types.type_base.RelationType` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_سبيك` | `graph_context.types.type_base.QuerySpec` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_شرط` | `graph_context.types.type_base.QueryCondition` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور` | `graph_context.types.type_base.QueryOperator` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_ينتيتي` | `graph_context.types.type_base.Entity` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_ينتيتي_نوع` | `graph_context.types.type_base.EntityType` | دالة |
| `جراف_كونتيكست_ترافيرسال_إنشاء_ترافيرسال_سبيك` | `graph_context.traversal.create_traversal_spec` | دالة |
| `جراف_كونتيكست_ترافيرسال_بريدث_أول_ترافيرسال` | `graph_context.traversal.BreadthFirstTraversal` | دالة |
| `جراف_كونتيكست_ترافيرسال_بريدث_أول_ترافيرسال_ترافيرس` | `graph_context.traversal.BreadthFirstTraversal.traverse` | دالة |
| `جراف_كونتيكست_ترافيرسال_ترافيرس` | `graph_context.traversal.traverse` | دالة |
| `جراف_كونتيكست_ترافيرسال_ترافيرسال_سبيك` | `graph_context.traversal.TraversalSpec` | دالة |
| `جراف_كونتيكست_ترافيرسال_ترافيرسال_ستراتيجي` | `graph_context.traversal.TraversalStrategy` | دالة |
| `جراف_كونتيكست_ترافيرسال_ترافيرسال_ستراتيجي_ترافيرس` | `graph_context.traversal.TraversalStrategy.traverse` | دالة |
| `جراف_كونتيكست_ترافيرسال_ترافيرسال_مسار` | `graph_context.traversal.TraversalPath` | دالة |
| `جراف_كونتيكست_ترافيرسال_جراف_ليك` | `graph_context.traversal.GraphLike` | دالة |
| `جراف_كونتيكست_ترافيرسال_جراف_ليك_جلب_ريلاتيونس` | `graph_context.traversal.GraphLike.get_relations` | دالة |
| `جراف_كونتيكست_ترافيرسال_جراف_ليك_جلب_ينتيتي` | `graph_context.traversal.GraphLike.get_entity` | دالة |
| `جراف_كونتيكست_ترافيرسال_ديبث_أول_ترافيرسال` | `graph_context.traversal.DepthFirstTraversal` | دالة |
| `جراف_كونتيكست_ترافيرسال_ديبث_أول_ترافيرسال_ترافيرس` | `graph_context.traversal.DepthFirstTraversal.traverse` | دالة |
| `جراف_كونتيكست_ستور_جراف_ستور_فاكتوري` | `graph_context.store.GraphStoreFactory` | دالة |
| `جراف_كونتيكست_ستور_جراف_ستور_فاكتوري_إنشاء` | `graph_context.store.GraphStoreFactory.create` | دالة |
| `جراف_كونتيكست_ستور_جراف_ستور_فاكتوري_ريجيستير_ستور_نوع` | `graph_context.store.GraphStoreFactory.register_store_type` | دالة |
| `جراف_كونتيكست_ستور_ستور_إعداد` | `graph_context.store.StoreConfig` | دالة |
| `جراف_كونتيكست_فاليداتيون_ستشيما_فاليداتور_ستشيما_فاليداتور` | `graph_context.validation.schema_validator.SchemaValidator` | دالة |
| `جراف_كونتيكست_فاليداتيون_ستشيما_فاليداتور_ستشيما_فاليداتور_فاليدات_ريلاتيون` | `graph_context.validation.schema_validator.SchemaValidator.validate_relation` | دالة |
| `جراف_كونتيكست_فاليداتيون_ستشيما_فاليداتور_ستشيما_فاليداتور_فاليدات_ينتيتي` | `graph_context.validation.schema_validator.SchemaValidator.validate_entity` | دالة |
| `جراف_كونتيكست_كاتشينج_إعداد_ذاكرة_مؤقتة_إعداد` | `graph_context.caching.config.CacheConfig` | دالة |
| `جراف_كونتيكست_كاتشينج_إعداد_ذاكرة_مؤقتة_إعداد_إلى_قاموس` | `graph_context.caching.config.CacheConfig.to_dict` | دالة |
| `جراف_كونتيكست_كاتشينج_إعداد_ذاكرة_مؤقتة_إعداد_جلب_مدة_حياة_فور_نوع` | `graph_context.caching.config.CacheConfig.get_ttl_for_type` | دالة |
| `جراف_كونتيكست_كاتشينج_إعداد_ذاكرة_مؤقتة_إعداد_فروم_قاموس` | `graph_context.caching.config.CacheConfig.from_dict` | دالة |
| `جراف_كونتيكست_كاتشينج_إعداد_ذاكرة_مؤقتة_ميتريكس` | `graph_context.caching.config.CacheMetrics` | دالة |
| `جراف_كونتيكست_كاتشينج_إعداد_ذاكرة_مؤقتة_ميتريكس_إلى_قاموس` | `graph_context.caching.config.CacheMetrics.to_dict` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ديسابليد_ذاكرة_مؤقتة_ستور` | `graph_context.caching.cache_store.DisabledCacheStore` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ديسابليد_ذاكرة_مؤقتة_ستور_احذف` | `graph_context.caching.cache_store.DisabledCacheStore.delete` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ديسابليد_ذاكرة_مؤقتة_ستور_امسح` | `graph_context.caching.cache_store.DisabledCacheStore.clear` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ديسابليد_ذاكرة_مؤقتة_ستور_جلب` | `graph_context.caching.cache_store.DisabledCacheStore.get` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ديسابليد_ذاكرة_مؤقتة_ستور_ضبط` | `graph_context.caching.cache_store.DisabledCacheStore.set` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور` | `graph_context.caching.cache_store.CacheStore` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_احذف` | `graph_context.caching.cache_store.CacheStore.delete` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_امسح` | `graph_context.caching.cache_store.CacheStore.clear` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_جلب` | `graph_context.caching.cache_store.CacheStore.get` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_سكان` | `graph_context.caching.cache_store.CacheStore.scan` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ستور_ضبط` | `graph_context.caching.cache_store.CacheStore.set` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ذاكرة_مؤقتة_ينتري` | `graph_context.caching.cache_store.CacheEntry` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ماناجير_ذاكرة_مؤقتة_ستور_ماناجير` | `graph_context.caching.cache_store_manager.CacheStoreManager` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ماناجير_ذاكرة_مؤقتة_ستور_ماناجير_امسح_كل` | `graph_context.caching.cache_store_manager.CacheStoreManager.clear_all` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ماناجير_ذاكرة_مؤقتة_ستور_ماناجير_جلب_ترافيرسال_ستور` | `graph_context.caching.cache_store_manager.CacheStoreManager.get_traversal_store` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ماناجير_ذاكرة_مؤقتة_ستور_ماناجير_جلب_ريلاتيون_ستور` | `graph_context.caching.cache_store_manager.CacheStoreManager.get_relation_store` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ماناجير_ذاكرة_مؤقتة_ستور_ماناجير_جلب_كويري_ستور` | `graph_context.caching.cache_store_manager.CacheStoreManager.get_query_store` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ستور_ماناجير_ذاكرة_مؤقتة_ستور_ماناجير_جلب_ينتيتي_ستور` | `graph_context.caching.cache_store_manager.CacheStoreManager.get_entity_store` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير` | `graph_context.caching.cache_manager.CacheManager` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_امسح` | `graph_context.caching.cache_manager.CacheManager.clear` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_جلب_ميتريكس` | `graph_context.caching.cache_manager.CacheManager.get_metrics` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_ديسابل` | `graph_context.caching.cache_manager.CacheManager.disable` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_هاندل_يفينت` | `graph_context.caching.cache_manager.CacheManager.handle_event` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_هل_اقرأ_فقط` | `graph_context.caching.cache_manager.CacheManager.is_read_only` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_هل_ينابليد` | `graph_context.caching.cache_manager.CacheManager.is_enabled` | دالة |
| `جراف_كونتيكست_كاتشينج_ذاكرة_مؤقتة_ماناجير_ذاكرة_مؤقتة_ماناجير_ينابل` | `graph_context.caching.cache_manager.CacheManager.enable` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_ذاكرة_مؤقتة_ترانساكتيون_ماناجير` | `graph_context.caching.cached_context.CacheTransactionManager` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_ذاكرة_مؤقتة_ترانساكتيون_ماناجير_بداية_ترانساكتيون` | `graph_context.caching.cached_context.CacheTransactionManager.begin_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_ذاكرة_مؤقتة_ترانساكتيون_ماناجير_تشيك_ترانساكتيون` | `graph_context.caching.cached_context.CacheTransactionManager.check_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_ذاكرة_مؤقتة_ترانساكتيون_ماناجير_رولباك_ترانساكتيون` | `graph_context.caching.cached_context.CacheTransactionManager.rollback_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_ذاكرة_مؤقتة_ترانساكتيون_ماناجير_كوميت_ترانساكتيون` | `graph_context.caching.cached_context.CacheTransactionManager.commit_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_ذاكرة_مؤقتة_ترانساكتيون_ماناجير_هل_ين_ترانساكتيون` | `graph_context.caching.cached_context.CacheTransactionManager.is_in_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست` | `graph_context.caching.cached_context.CachedGraphContext` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_إنشاء_ريلاتيون` | `graph_context.caching.cached_context.CachedGraphContext.create_relation` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_إنشاء_ينتيتي` | `graph_context.caching.cached_context.CachedGraphContext.create_entity` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_احذف_ريلاتيون` | `graph_context.caching.cached_context.CachedGraphContext.delete_relation` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_احذف_ينتيتي` | `graph_context.caching.cached_context.CachedGraphContext.delete_entity` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_بداية_ترانساكتيون` | `graph_context.caching.cached_context.CachedGraphContext.begin_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_ترافيرس` | `graph_context.caching.cached_context.CachedGraphContext.traverse` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_جلب_ريلاتيون` | `graph_context.caching.cached_context.CachedGraphContext.get_relation` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_جلب_ينتيتي` | `graph_context.caching.cached_context.CachedGraphContext.get_entity` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_حدّث_ريلاتيون` | `graph_context.caching.cached_context.CachedGraphContext.update_relation` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_حدّث_ينتيتي` | `graph_context.caching.cached_context.CachedGraphContext.update_entity` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_ديسابل_كاتشينج` | `graph_context.caching.cached_context.CachedGraphContext.disable_caching` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_رولباك_ترانساكتيون` | `graph_context.caching.cached_context.CachedGraphContext.rollback_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_كلينوب` | `graph_context.caching.cached_context.CachedGraphContext.cleanup` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_كوميت_ترانساكتيون` | `graph_context.caching.cached_context.CachedGraphContext.commit_transaction` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_كويري` | `graph_context.caching.cached_context.CachedGraphContext.query` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_يملك_ريلاتيون_نوع` | `graph_context.caching.cached_context.CachedGraphContext.has_relation_type` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_يملك_ينتيتي_نوع` | `graph_context.caching.cached_context.CachedGraphContext.has_entity_type` | دالة |
| `جراف_كونتيكست_كاتشينج_مخزّن_كونتيكست_مخزّن_جراف_كونتيكست_ينابل_كاتشينج` | `graph_context.caching.cached_context.CachedGraphContext.enable_caching` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست` | `graph_context.context_base.BaseGraphContext` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_إنشاء_ريلاتيون` | `graph_context.context_base.BaseGraphContext.create_relation` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_إنشاء_ينتيتي` | `graph_context.context_base.BaseGraphContext.create_entity` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_احذف_ريلاتيون` | `graph_context.context_base.BaseGraphContext.delete_relation` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_احذف_ينتيتي` | `graph_context.context_base.BaseGraphContext.delete_entity` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_بداية_ترانساكتيون` | `graph_context.context_base.BaseGraphContext.begin_transaction` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_ترافيرس` | `graph_context.context_base.BaseGraphContext.traverse` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_جلب_ريلاتيون` | `graph_context.context_base.BaseGraphContext.get_relation` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_جلب_ينتيتي` | `graph_context.context_base.BaseGraphContext.get_entity` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_حدّث_ريلاتيون` | `graph_context.context_base.BaseGraphContext.update_relation` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_حدّث_ينتيتي` | `graph_context.context_base.BaseGraphContext.update_entity` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_رولباك_ترانساكتيون` | `graph_context.context_base.BaseGraphContext.rollback_transaction` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_ريجيستير_ريلاتيون_نوع` | `graph_context.context_base.BaseGraphContext.register_relation_type` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_ريجيستير_ينتيتي_نوع` | `graph_context.context_base.BaseGraphContext.register_entity_type` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_فاليدات_ريلاتيون` | `graph_context.context_base.BaseGraphContext.validate_relation` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_فاليدات_ينتيتي` | `graph_context.context_base.BaseGraphContext.validate_entity` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_كلينوب` | `graph_context.context_base.BaseGraphContext.cleanup` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_كوميت_ترانساكتيون` | `graph_context.context_base.BaseGraphContext.commit_transaction` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_كويري` | `graph_context.context_base.BaseGraphContext.query` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_يملك_ريلاتيون_نوع` | `graph_context.context_base.BaseGraphContext.has_relation_type` | دالة |
| `جراف_كونتيكست_كونتيكست_أساس_أساس_جراف_كونتيكست_يملك_ينتيتي_نوع` | `graph_context.context_base.BaseGraphContext.has_entity_type` | دالة |
| `جراف_كونتيكست_ماناجير_ترانساكتيون_ماناجير_ترانساكتيون_ماناجير` | `graph_context.manager.transaction_manager.TransactionManager` | دالة |
| `جراف_كونتيكست_ماناجير_ترانساكتيون_ماناجير_ترانساكتيون_ماناجير_بداية_ترانساكتيون` | `graph_context.manager.transaction_manager.TransactionManager.begin_transaction` | دالة |
| `جراف_كونتيكست_ماناجير_ترانساكتيون_ماناجير_ترانساكتيون_ماناجير_تشيك_ترانساكتيون` | `graph_context.manager.transaction_manager.TransactionManager.check_transaction` | دالة |
| `جراف_كونتيكست_ماناجير_ترانساكتيون_ماناجير_ترانساكتيون_ماناجير_رولباك_ترانساكتيون` | `graph_context.manager.transaction_manager.TransactionManager.rollback_transaction` | دالة |
| `جراف_كونتيكست_ماناجير_ترانساكتيون_ماناجير_ترانساكتيون_ماناجير_كوميت_ترانساكتيون` | `graph_context.manager.transaction_manager.TransactionManager.commit_transaction` | دالة |
| `جراف_كونتيكست_ماناجير_ترانساكتيون_ماناجير_ترانساكتيون_ماناجير_هل_ين_ترانساكتيون` | `graph_context.manager.transaction_manager.TransactionManager.is_in_transaction` | دالة |
| `جراف_كونتيكست_ماناجير_ريلاتيون_ماناجير_ريلاتيون_ماناجير` | `graph_context.manager.relation_manager.RelationManager` | دالة |
| `جراف_كونتيكست_ماناجير_ريلاتيون_ماناجير_ريلاتيون_ماناجير_إنشاء` | `graph_context.manager.relation_manager.RelationManager.create` | دالة |
| `جراف_كونتيكست_ماناجير_ريلاتيون_ماناجير_ريلاتيون_ماناجير_احذف` | `graph_context.manager.relation_manager.RelationManager.delete` | دالة |
| `جراف_كونتيكست_ماناجير_ريلاتيون_ماناجير_ريلاتيون_ماناجير_جلب` | `graph_context.manager.relation_manager.RelationManager.get` | دالة |
| `جراف_كونتيكست_ماناجير_ريلاتيون_ماناجير_ريلاتيون_ماناجير_حدّث` | `graph_context.manager.relation_manager.RelationManager.update` | دالة |
| `جراف_كونتيكست_ماناجير_كويري_ماناجير_كويري_ماناجير` | `graph_context.manager.query_manager.QueryManager` | دالة |
| `جراف_كونتيكست_ماناجير_كويري_ماناجير_كويري_ماناجير_ترافيرس` | `graph_context.manager.query_manager.QueryManager.traverse` | دالة |
| `جراف_كونتيكست_ماناجير_كويري_ماناجير_كويري_ماناجير_كويري` | `graph_context.manager.query_manager.QueryManager.query` | دالة |
| `جراف_كونتيكست_ماناجير_ينتيتي_ماناجير_ينتيتي_ماناجير` | `graph_context.manager.entity_manager.EntityManager` | دالة |
| `جراف_كونتيكست_ماناجير_ينتيتي_ماناجير_ينتيتي_ماناجير_إنشاء` | `graph_context.manager.entity_manager.EntityManager.create` | دالة |
| `جراف_كونتيكست_ماناجير_ينتيتي_ماناجير_ينتيتي_ماناجير_احذف` | `graph_context.manager.entity_manager.EntityManager.delete` | دالة |
| `جراف_كونتيكست_ماناجير_ينتيتي_ماناجير_ينتيتي_ماناجير_جلب` | `graph_context.manager.entity_manager.EntityManager.get` | دالة |
| `جراف_كونتيكست_ماناجير_ينتيتي_ماناجير_ينتيتي_ماناجير_حدّث` | `graph_context.manager.entity_manager.EntityManager.update` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت` | `graph_context.event_system.GraphEvent` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم` | `graph_context.event_system.EventSystem` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم_إنشاء_ميتاداتا` | `graph_context.event_system.EventSystem.create_metadata` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم_ديسابل` | `graph_context.event_system.EventSystem.disable` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم_سوبسكريب` | `graph_context.event_system.EventSystem.subscribe` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم_ونسوبسكريب` | `graph_context.event_system.EventSystem.unsubscribe` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم_يميت` | `graph_context.event_system.EventSystem.emit` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_سيستيم_ينابل` | `graph_context.event_system.EventSystem.enable` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_كونتيكست` | `graph_context.event_system.EventContext` | دالة |
| `جراف_كونتيكست_يفينت_سيستيم_يفينت_ميتاداتا` | `graph_context.event_system.EventMetadata` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_باكيند_خطأ` | `graph_context.exceptions.BackendError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_ترانساكتيون_خطأ` | `graph_context.exceptions.TransactionError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_جراف_كونتيكست_خطأ` | `graph_context.exceptions.GraphContextError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_دوبليكات_ريلاتيون_خطأ` | `graph_context.exceptions.DuplicateRelationError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_دوبليكات_ينتيتي_خطأ` | `graph_context.exceptions.DuplicateEntityError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_ريلاتيون_نوت_فاوند_خطأ` | `graph_context.exceptions.RelationNotFoundError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_ريلاتيون_نوع_نوت_فاوند_خطأ` | `graph_context.exceptions.RelationTypeNotFoundError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_ستشيما_خطأ` | `graph_context.exceptions.SchemaError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_فاليداتيون_خطأ` | `graph_context.exceptions.ValidationError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_كويري_خطأ` | `graph_context.exceptions.QueryError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_ينتيتي_نوت_فاوند_خطأ` | `graph_context.exceptions.EntityNotFoundError` | دالة |
| `جراف_كونتيكست_يكسيبتيونس_ينتيتي_نوع_نوت_فاوند_خطأ` | `graph_context.exceptions.EntityTypeNotFoundError` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور` | `graph_context.interfaces.store.GraphStore` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_إنشاء_ريلاتيون` | `graph_context.interfaces.store.GraphStore.create_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_إنشاء_ينتيتي` | `graph_context.interfaces.store.GraphStore.create_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_احذف_ريلاتيون` | `graph_context.interfaces.store.GraphStore.delete_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_احذف_ينتيتي` | `graph_context.interfaces.store.GraphStore.delete_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_بداية_ترانساكتيون` | `graph_context.interfaces.store.GraphStore.begin_transaction` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_ترافيرس` | `graph_context.interfaces.store.GraphStore.traverse` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_جلب_ريلاتيون` | `graph_context.interfaces.store.GraphStore.get_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_جلب_ينتيتي` | `graph_context.interfaces.store.GraphStore.get_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_حدّث_ريلاتيون` | `graph_context.interfaces.store.GraphStore.update_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_حدّث_ينتيتي` | `graph_context.interfaces.store.GraphStore.update_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_رولباك_ترانساكتيون` | `graph_context.interfaces.store.GraphStore.rollback_transaction` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_كوميت_ترانساكتيون` | `graph_context.interfaces.store.GraphStore.commit_transaction` | دالة |
| `جراف_كونتيكست_ينتيرفاسيس_ستور_جراف_ستور_كويري` | `graph_context.interfaces.store.GraphStore.query` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست` | `graph_context.interface.GraphContext` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_إنشاء_ريلاتيون` | `graph_context.interface.GraphContext.create_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_إنشاء_ينتيتي` | `graph_context.interface.GraphContext.create_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_احذف_ينتيتي` | `graph_context.interface.GraphContext.delete_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_بداية_ترانساكتيون` | `graph_context.interface.GraphContext.begin_transaction` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_ترافيرس` | `graph_context.interface.GraphContext.traverse` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_جلب_ريلاتيون` | `graph_context.interface.GraphContext.get_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_جلب_ينتيتي` | `graph_context.interface.GraphContext.get_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_حدّث_ريلاتيون` | `graph_context.interface.GraphContext.update_relation` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_حدّث_ينتيتي` | `graph_context.interface.GraphContext.update_entity` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_رولباك_ترانساكتيون` | `graph_context.interface.GraphContext.rollback_transaction` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_كلينوب` | `graph_context.interface.GraphContext.cleanup` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_كوميت_ترانساكتيون` | `graph_context.interface.GraphContext.commit_transaction` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_كويري` | `graph_context.interface.GraphContext.query` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_يملك_ريلاتيون_نوع` | `graph_context.interface.GraphContext.has_relation_type` | دالة |
| `جراف_كونتيكست_ينتيرفاك_جراف_كونتيكست_يملك_ينتيتي_نوع` | `graph_context.interface.GraphContext.has_entity_type` | دالة |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_DICT` | `graph_context.types.type_base.PropertyType.DICT` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_FLOAT` | `graph_context.types.type_base.PropertyType.FLOAT` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_LIST` | `graph_context.types.type_base.PropertyType.LIST` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_UUID` | `graph_context.types.type_base.PropertyType.UUID` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_بولين` | `graph_context.types.type_base.PropertyType.BOOLEAN` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_تاريخ_ووقت` | `graph_context.types.type_base.PropertyType.DATETIME` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_نص` | `graph_context.types.type_base.PropertyType.STRING` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_بروبيرتي_نوع_ينتيجير` | `graph_context.types.type_base.PropertyType.INTEGER` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_ترافيرسال_ديريكتيون_ANY` | `graph_context.types.type_base.TraversalDirection.ANY` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_ترافيرسال_ديريكتيون_اوتباوند` | `graph_context.types.type_base.TraversalDirection.OUTBOUND` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_ترافيرسال_ديريكتيون_ينباوند` | `graph_context.types.type_base.TraversalDirection.INBOUND` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_ENDS_WITH` | `graph_context.types.type_base.QueryOperator.ENDS_WITH` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_IN` | `graph_context.types.type_base.QueryOperator.IN` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_LESS_THAN` | `graph_context.types.type_base.QueryOperator.LESS_THAN` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_LESS_THAN_OR_EQUAL` | `graph_context.types.type_base.QueryOperator.LESS_THAN_OR_EQUAL` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_NOT_IN` | `graph_context.types.type_base.QueryOperator.NOT_IN` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_NOT_يحتوي` | `graph_context.types.type_base.QueryOperator.NOT_CONTAINS` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_NOT_يكوالس` | `graph_context.types.type_base.QueryOperator.NOT_EQUALS` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_REGEX` | `graph_context.types.type_base.QueryOperator.REGEX` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_جريتير_THAN` | `graph_context.types.type_base.QueryOperator.GREATER_THAN` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_جريتير_THAN_OR_EQUAL` | `graph_context.types.type_base.QueryOperator.GREATER_THAN_OR_EQUAL` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_ستارتس_WITH` | `graph_context.types.type_base.QueryOperator.STARTS_WITH` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_يحتوي` | `graph_context.types.type_base.QueryOperator.CONTAINS` | ثابت |
| `جراف_كونتيكست_أنواع_نوع_أساس_كويري_وبيراتور_يكوالس` | `graph_context.types.type_base.QueryOperator.EQUALS` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_QUERY_يكسيكوتيد` | `graph_context.event_system.GraphEvent.QUERY_EXECUTED` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_TYPE_موديفيد` | `graph_context.event_system.GraphEvent.TYPE_MODIFIED` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ترافيرسال_يكسيكوتيد` | `graph_context.event_system.GraphEvent.TRAVERSAL_EXECUTED` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ترانساكتيون_BEGIN` | `graph_context.event_system.GraphEvent.TRANSACTION_BEGIN` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ترانساكتيون_رولباك` | `graph_context.event_system.GraphEvent.TRANSACTION_ROLLBACK` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ترانساكتيون_كوميت` | `graph_context.event_system.GraphEvent.TRANSACTION_COMMIT` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ريلاتيون_BULK_WRITE` | `graph_context.event_system.GraphEvent.RELATION_BULK_WRITE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ريلاتيون_BULK_احذف` | `graph_context.event_system.GraphEvent.RELATION_BULK_DELETE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ريلاتيون_READ` | `graph_context.event_system.GraphEvent.RELATION_READ` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ريلاتيون_WRITE` | `graph_context.event_system.GraphEvent.RELATION_WRITE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ريلاتيون_احذف` | `graph_context.event_system.GraphEvent.RELATION_DELETE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ستشيما_موديفيد` | `graph_context.event_system.GraphEvent.SCHEMA_MODIFIED` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ينتيتي_BULK_WRITE` | `graph_context.event_system.GraphEvent.ENTITY_BULK_WRITE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ينتيتي_BULK_احذف` | `graph_context.event_system.GraphEvent.ENTITY_BULK_DELETE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ينتيتي_READ` | `graph_context.event_system.GraphEvent.ENTITY_READ` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ينتيتي_WRITE` | `graph_context.event_system.GraphEvent.ENTITY_WRITE` | ثابت |
| `جراف_كونتيكست_يفينت_سيستيم_جراف_يفينت_ينتيتي_احذف` | `graph_context.event_system.GraphEvent.ENTITY_DELETE` | ثابت |
