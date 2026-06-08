# Gateway Rust

Gateway Rust is a desktop protocol-converter gateway written in Rust language. 
The current implementation supports 
- Client: Modbus, IEC101, IEC103, IEC104, DNP3. IEC61850
- Server: IEC 60870-5-104. Modbus, IEC61850

## Build Modes

Gateway Rust supports three deployment binaries:

- `desktop`: local all-in-one Windows app. The UI and protocol runtime run in the same process through `DirectRuntime`, and no remote Connection button is shown.
- `remote_client`: remote-only Windows operator UI. It does not start a local protocol runtime and connects to a gateway server through the Connection dialog.
- `web_server`: headless gateway runtime/server for Windows or Debian/Linux.

