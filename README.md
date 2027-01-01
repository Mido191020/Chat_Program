# P2P LAN Chat Application (C# / .NET WinForms)

A peer-to-peer Windows desktop chat application built in C# (.NET Framework 4.7.2 WinForms) during a Software Engineering Internship at **Raya Holding**, using asynchronous UDP sockets (`BeginReceiveFrom`) and parameterized SQL Server message logging.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Architecture & Data Flow

Each desktop client binds a local IPv4 UDP endpoint and communicates directly with a peer endpoint on the local network — no central relay server is required. Incoming datagrams are handled asynchronously via `Socket.BeginReceiveFrom` and marshaled safely back onto the WinForms UI thread with `BeginInvoke`.

```mermaid
flowchart LR
    subgraph PeerA["Peer A (WinForms · Form1.cs)"]
        UI["WinForms UI Thread"]
        UDP["UDP Socket (AddressFamily.InterNetwork)"]
        DB[("SQL Server (clientlogs table)")]
        UI -->|"sck.Send(UTF-8 bytes)"| UDP
        UDP -->|"BeginReceiveFrom -> BeginInvoke"| UI
        UI -->|"Parameterized INSERT / SELECT"| DB
    end

    UDP <-->|"Direct LAN UDP Datagrams"| PeerB["Peer B (Remote IP:Port)"]
```

### Screenshot

![Chat Application UI](Screenshot%202023-09-18%20152638.png)

---

## Configuration

The SQL Server connection string in `Form1.cs` reads from the `CHAT_DB_CONNECTION` environment variable, falling back to LocalDB if unset:

| Variable | Description | Default Value |
| :--- | :--- | :--- |
| `CHAT_DB_CONNECTION` | SQL Server connection string for chat history persistence | `Server=(localdb)\MSSQLLocalDB;Database=client logs;Integrated Security=True;` |

Expected table schema (`clientlogs`):
```sql
CREATE TABLE clientlogs (
    SenderIP        NVARCHAR(64),
    ReceiverIP      NVARCHAR(64),
    MessageText     NVARCHAR(MAX),
    MessageDateTime DATETIME,
    IPAddress       NVARCHAR(64),
    LogDateTime     DATETIME
);
```

---

## Project Structure

```text
.
├── .github/workflows/          # GitHub Actions .NET workflow configs
├── .gitignore                  # Ignores .vs/, bin/, obj/, .exe, .pdb
├── App.config                  # .NET Framework 4.7.2 runtime config
├── Chat Program.csproj         # MSBuild / Visual Studio project file
├── Chat Program.sln            # Visual Studio solution
├── Form1.cs                    # UDP socket lifecycle, async receive callback, SQL logging
├── Form1.Designer.cs           # WinForms layout definitions
├── Form1.resx                  # Form resources
├── LICENSE                     # MIT License
├── Program.cs                  # Application entry point
├── Properties/                 # Assembly info, resources, settings
└── Screenshot 2023-09-18 152638.png
```

---

## Build & Run (Windows)

Requires **Windows** and **Visual Studio** with the **.NET Desktop Development** workload (.NET Framework 4.7.2 targeting pack) plus **SQL Server / LocalDB**.

1. Create the `client logs` database and `clientlogs` table (or set `CHAT_DB_CONNECTION`).
2. Open `Chat Program.sln` in Visual Studio and build (`Ctrl+Shift+B`).
3. Launch two instances, assign distinct local/remote ports (e.g., `8000` <-> `8001`), click **Start**, and exchange messages over LAN.

---

## Limitations & Engineering Trade-offs

- **Unreliable Transport (UDP):** UDP provides low-latency datagrams without delivery guarantees, ordering, or retransmissions.
- **No Transport Encryption:** Messages are sent as plaintext UTF-8 bytes over the local subnet.
- **UI-Thread Database Calls:** SQL Server inserts and startup history queries execute synchronously inside button handlers (`Startbutton_Click`, `sendbutton2_Click`); a production version would offload DB I/O with `async`/`await`.
- **Internship Prototype Scope:** Built as an internship learning deliverable without automated unit tests; kept clean and documented as an architectural stepping stone to lower-level C socket programming.

---

## License

Copyright (c) 2026 Ahmed Tarek. Licensed under the [MIT License](LICENSE).
