# EventGuard

EventGuard is a Python-based Host Intrusion Detection System (HIDS)
designed to monitor Windows security events, identify suspicious
activity and generate alerts using configurable detection rules.

## Motivation

I started this project to develop a deeper understanding of how
security monitoring tools collect, analyse and correlate events
to detect potential threats.

The project also aims to provide a practical security monitoring
tool that can be used on a personal Windows computer.

## Planned Features

- Windows Event Log collection and parsing
- Real-time security event monitoring
- Configurable detection rules using YAML
- Event correlation and threshold-based detection
- Alert generation and severity classification
- MITRE ATT&CK technique mapping
- Interactive security dashboard
- False positive analysis and detection evaluation

## Planned Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core application development |
| PyWin32 | Windows Event Log collection |
| SQLite | Event and alert storage |
| YAML | Detection rule configuration |
| Streamlit | Security dashboard |
| Pytest | Automated testing |

## Project Status

Currently in the initial development stage.

## Roadmap

- [x] Research Windows Event Logs
- [x] Define system architecture
- [x] Set up development environment
- [ ] Implement log collection
- [ ] Develop XML event parser
- [ ] Implement database storage
- [ ] Build detection engine
- [ ] Implement alert management
- [ ] Develop security dashboard
- [ ] Test and evaluate detection performance
- [ ] Release version 1.0