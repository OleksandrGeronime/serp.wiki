# Service Specs

Service `.sidl` files under `specs/services/` bind one concrete service to the interfaces it implements and consumes. The current flat format generates a base class and a separate product-owned concrete implementation.

## Example

```yaml
service:
  name: ClimateManager
  version:
    major: 1
    minor: 0
  type: generated

implements:
  - IClimateManager

uses:
  - IClimateHal
  - IPersistenceService
```

`implements` lists provided contracts. `uses` lists typed dependencies injected into the generated base/concrete constructor path. Unknown or cyclic dependencies fail validation.

## Generated and product files

```text
<gen_dir>/services/climate/ClimateManager/
  IClimateManager.hpp
  IClimateManagerTypes.hpp          # when needed
  ClimateManagerBase.hpp/.cpp
  adapters/
  mocks/

src/services/climate/ClimateManager/
  ClimateManager.hpp/.cpp
  commands/
```

Inheritance and namespaces:

```text
ClimateProduct::IClimateManager
              ↑
ClimateProduct::ClimateManager::ClimateManagerBase
              ↑
ClimateProduct::ClimateManager::ClimateManager
```

The product implementation is named exactly like the service; there is no current generated-concrete or `Impl` tier.

## Service kinds

Generated services own normal product behavior. Adapter/external contracts define integration boundaries and use provider metadata/source selection described in [External Adapters](External-Adapters). Mocks are generated for tests and simulation, not used as production providers.

## Host services

A service that owns restartable groups declares the host contract (`host: true`) and is marked `<<host>>` in deployment architecture. Ownership/group validation is described in [Service Ownership](Service-Ownership).

## Related pages

- [Interfaces](Interfaces)
- [Generated Code Layout](Generated-Code-Layout)
- [Services & Lifecycle](Services-and-Lifecycle)
- [External Adapters](External-Adapters)
