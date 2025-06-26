<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Advanced Context Usage</h1>
<p>The Context system is Puffinflow's powerful data sharing mechanism that goes far beyond simple variables. It provides type safety, validation, caching, secrets management, and more - all designed to make your workflows robust and maintainable.</p>
<h2>Overview</h2>
<p>The Context object provides several data storage mechanisms:</p>

Method | Use Case | Features
-- | -- | --
set_variable() | General data sharing | Simple, flexible
set_typed_variable() | Type-safe data | Locks Python types
set_validated_data() | Structured data | Pydantic validation
set_constant() | Configuration | Immutable values
set_secret() | Sensitive data | Secure storage
set_cached() | Temporary data | TTL expiration
set_state() | Per-state scratch | State-local data


<p>The Context system gives you all the tools you need to build robust, maintainable workflows. Start with simple variables and add complexity as your use case demands! 🐧</p></body></html><!--EndFragment-->
</body>
</html>