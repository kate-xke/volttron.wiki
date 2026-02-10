
**Team:** Crazy Coders  
**Date:** February 10, 2026  
**Version:** 1.0

---

## Title

Extending Write Access Functionality in VOLTTRON Home Assistant Driver for Additional Device Types

---

## Context and Scope

### Background
**Sponsor:** U.S. Department of Energy

VOLTTRON is an open-source platform for building energy management. The Home Assistant Driver currently supports write access for only **lights** (state/brightness) and **thermostats** (state/temperature). This limitation restricts VOLTTRON's utility in comprehensive building automation scenarios.

### Problem
Building automation requires control over diverse device types. The current implementation lacks an extensible framework, requiring manual coding for each new device type.

### Scope

**In Scope:**
- Generic framework for mapping VOLTTRON commands to Home Assistant service calls
- **2-3 new device types:** Switches (priority 1), Fans (priority 2), Covers (optional)
- Backward compatibility with existing lights/thermostats
- Comprehensive integration tests and documentation
- **Stretch:** Testing on real Home Assistant hardware

**Out of Scope:**
- Lock devices, media players (future work)
- GUI/configuration tools
- Real-time performance optimization

---

## Goals and Non-Goals

### Goals

**Official Course Goals:**
1. Expand write access functionality beyond lights and thermostats
2. Update integration tests and documentation for Home Assistant Driver
3. **Stretch:** Test on real Home Assistant device (requires IP/API key)

**Technical Goals:**
- Extensible framework for easy addition of new device types
- Reduce code duplication through abstraction
- Maintain backward compatibility
- Achieve >70% test coverage

### Non-Goals
- Production-grade performance optimization
- Support for all possible Home Assistant devices (proof of concept only)
- Advanced error recovery mechanisms
- Multiple Home Assistant version compatibility

---

## Proposed Design

### Architecture

```
VOLTTRON Platform
       ↓
   HA Driver Agent
       ↓
Device Command Router ──→ Handler Registry
       ↓                           ↓
   Validates & Routes    ┌─────────┴─────────┐
       ↓                 ↓         ↓         ↓
Abstract Handler ←── Light    Switch    Fan
   Base Class       Handler   Handler  Handler
       ↓                 ↓         ↓         ↓
Home Assistant API
```

### Core Components

1. **Device Command Router**: Entry point that validates commands and routes to appropriate handler
2. **Handler Registry**: Maps device types to handler instances
3. **Abstract Handler Base**: Common interface (`execute_command()`, `validate_parameters()`, `get_supported_commands()`)
4. **Concrete Handlers**:
   - Light (existing, refactored)
   - Switch (new - on/off/toggle)
   - Fan (new - on/off/speed/oscillate)
   - Cover (optional - open/close/position)

### Configuration Example

```yaml
driver_config:
  ha_url: "http://homeassistant.local:8123"
  access_token: "${HA_ACCESS_TOKEN}"
  
devices:
  - device_id: "living_room_light"
    entity_id: "light.living_room"
    device_type: "light"
      
  - device_id: "porch_switch"
    entity_id: "switch.front_porch"
    device_type: "switch"
      
  - device_id: "bedroom_fan"
    entity_id: "fan.bedroom_ceiling"
    device_type: "fan"
```

### Command Flow
1. VOLTTRON agent → HA Driver (RPC call)
2. Command Router validates device/command
3. Registry provides appropriate handler
4. Handler translates to HA service call
5. Execute API call → Return result

---

## Alternatives Considered

**1. Separate Driver per Device Type**  
Create individual agents (LightDriver, FanDriver, etc.). *Rejected:* Massive code duplication and deployment complexity.

**2. Generic Pass-Through**  
Pass commands directly to HA without translation. *Rejected:* No validation, exposes HA internals, poor maintainability.

**3. Configuration-Driven Mapping**  
Define command mappings in YAML instead of code. *Rejected for v1:* Too complex to configure/debug. Consider for future.

---

## Risks and Tradeoffs

### Key Risks

| Risk | Mitigation |
|------|------------|
| Home Assistant API changes | Pin to specific HA version; document compatibility |
| Time constraints (may not finish 3rd device) | Prioritize: Switch → Fan → Cover optional |
| Testing environment setup difficulty | Use Docker; allocate time in Week 1 |
| Team coordination challenges | Git workflow + code reviews + regular standups |

### Main Tradeoffs

- **Abstraction overhead vs. direct implementation**: Building extensible framework takes more time upfront but demonstrates SE principles
- **Test coverage vs. speed**: Targeting 70% instead of 90%+ to stay on schedule
- **Feature completeness vs. delivery**: Ship 2 solid devices rather than 3 buggy ones

---

## Open Questions

**Technical:**
1. Docker vs. mock server for HA testing? → Research Docker setup (Week 1)
2. Error handling: retry logic? how many attempts? → Review existing code
3. Configuration validation: at startup or on-demand? → Design in Phase 1
4. Regression testing: which existing tests must pass? → Audit current tests

**Process:**
5. Git workflow: branching strategy? PR approvals? → Decide in sprint planning
6. Work division: who owns which device/tests/docs? → Assign in sprint planning  
7. **Real hardware:** Does anyone have Home Assistant setup? → Survey team

---

## Implementation Timeline

| Phase | Weeks | Tasks |
|-------|-------|-------|
| **Foundation** | 1-3 (Feb 10 - Mar 2) | Study existing code, design base class, setup test env |
| **Core Framework** | 4-5 (Mar 3 - Mar 16) | Refactor light handler, implement router/registry, regression tests |
| **Switch Handler** | 6-7 (Mar 17 - Mar 30) | Implement + test + document Switch |
| **Fan Handler** | 8-9 (Mar 31 - Apr 13) | Implement + test + document Fan |
| **Polish & Demo** | 10 (Apr 14 - Apr 20) | Cover (optional), final tests, docs, **real HW testing**, presentation |

**Presentation: April 20, 2026**

---

## Success Criteria

**Must Have:**
- ✅ Extensible framework via abstract base class
- ✅ 2+ new device types working (Switch + Fan minimum)
- ✅ Backward compatibility maintained
- ✅ Unit + integration tests with >70% coverage
- ✅ Complete documentation (API ref, examples, dev guide)

**Nice to Have:**
- Cover handler (3rd device)
- Configuration validation
- Performance benchmarks

**Stretch Goal:**
- Successfully tested on real Home Assistant hardware with live devices

---

## References

**Official Resources:**
- [Home Assistant API](https://developers.home-assistant.io/docs/api/rest)
- [Home Assistant Entity Object](https://developers.home-assistant.io/docs/core/entity)
- [VOLTTRON HA Driver Docs](https://volttron.readthedocs.io/en/releases-9.x/agent-framework/driver-framework/home-assistant/HomeAssistantDriver.html)
- [HA Driver Source Code](https://github.com/cs5500-neu/volttron/blob/main/services/core/PlatformDriverAgent/platform_driver/interfaces/home_assistant.py)
- [VOLTTRON Documentation](https://volttron.readthedocs.io/en/main/index.html)
