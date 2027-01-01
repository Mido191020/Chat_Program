# UDP Chat Program for Windows Forms  

A peer-to-peer chat application using UDP, built with .NET Framework 4.7.2. Logs messages to Microsoft SQL Server.  

**⚠️ Use only on trusted networks. No encryption or authentication.**  

## Requirements  
- Windows + Visual Studio 2019+  
- .NET Framework 4.7.2 targeting pack  
- SQL Server instance (configure connection in `Form1.cs`)  

## Setup  
1. Clone and open `Chat Program.sln`.  
2. Update `connectionString` in `Form1.cs` (line 130) to your SQL Server.  
3. Ensure SQL table `clientlogs` exists with columns:  
   ```sql  
   CREATE TABLE clientlogs (  
       SenderIP NVARCHAR(45),  
       ReceiverIP NVARCHAR(45),  
       MessageText NVARCHAR(MAX),  
       MessageDateTime DATETIME,  
       IPAddress NVARCHAR(45),  
       LogDateTime DATETIME  
   );  
   ```  

## Running  
- Build and run on two machines.  
- Set local/remote IP and ports in the UI.  
- Click **Start** to begin chatting.  

## Notes  
- Hardcoded fallback IP (`192.168.1.3`) in `GetLocalIP()`.  
- CI pipeline builds via GitHub Actions (`.github/workflows`).  
- No automated tests or license included.  

## Security  
- **Do not expose to untrusted networks.**  
- Avoid committing machine-specific SQL credentials.
