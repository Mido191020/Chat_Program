# UDP Chat Program

A Windows Forms desktop application for exchanging text messages directly between two peers over UDP. It also reads and writes message records in Microsoft SQL Server.

## Requirements

- Windows and Visual Studio with the .NET Framework 4.7.2 targeting pack.
- A SQL Server instance and a database/table matching the queries in `Form1.cs`.
- Network access between the two peers and matching local/remote IP and port settings.

This application uses UDP and does not provide message delivery guarantees, encryption, or peer authentication. Use it only on a trusted network.

## Configure the database

Update the `connectionString` field in `Form1.cs` to identify your SQL Server and database. Do not commit machine-specific credentials or connection details.

The application expects a `clientlogs` table with the columns used by its queries: `SenderIP`, `ReceiverIP`, `MessageText`, `MessageDateTime`, `IPAddress`, and `LogDateTime`.

## Build and run

Open `Chat Program.sln` in Visual Studio, restore any required framework references, and build the solution. Start the application on both peers, set each peer's local and friend IP/port values, then select **Start**.

The project has no automated test suite. The receive callback decodes messages as UTF-8 and dispatches UI updates to the Windows Forms thread.
