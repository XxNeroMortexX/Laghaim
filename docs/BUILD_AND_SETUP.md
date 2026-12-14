# Build and Setup Notes

## Scope and prerequisites

The checkout is a collection of Windows Visual Studio projects rather than one unified build. Use a clean, authorized source checkout and obtain proprietary game assets separately from an authorized source. Do not use this repository to distribute client or server runtime packages.

The legacy client solution is `KR-Client/Laghaim_Client/Laghaim_2010.sln`; its solution configurations include `KP_Release_Game|Win32`, `KP_Debug_Game|Win32`, `TH_Release_Game|Win32`, and `TH_Debug_Game|Win32`. The projects were authored for older Visual C++ toolsets and DirectX SDK headers/libraries. A clean build may require the original supported toolchain. A local incremental VS 2022 build using existing engine objects is not a substitute for a reproducible clean build.

Example commands from the workspace root:

    msbuild KR-Client\Laghaim_Client\Laghaim_2010.sln /p:Configuration=KP_Release_Game /p:Platform=Win32
    msbuild KR-Server\Laghaim.sln /p:Configuration=Release

The server projects are in `KR-Server/` and `KR-Dev-Server/`; companion utilities are in `KR-Client-Tools/` and `KR-Server-Tools/`. Follow each solution's configuration and deployment assumptions. No workspace-wide test command exists.

Boost 1.66 appears in the client build dependencies. The server and tools also depend on project-specific database/client libraries and legacy support libraries. Third-party packages are intentionally not included in this publication baseline. Obtain each dependency from its official source, review its license, and follow its own build documentation.

## Client setup

1. Build the required client configuration using an authorized source tree and compatible toolchain.
2. Obtain the matching data archives, textures, models, and other runtime assets through authorized channels; they are not source-controlled here.
3. Configure a local test server using its private configuration and database. Keep credentials outside the repository.
4. Set the process working directory to the client runtime directory expected by its relative asset/config paths.
5. Validate authentication, character creation, world routing, and resource rendering against an isolated test environment.

Do not commit client executables, PDBs, DLLs, archives, account data, or runtime logs.

## Server and database setup

1. Install the supported database engine and client libraries required by the selected server project.
2. Create an isolated development database from an authorized schema and data source. Database dumps and user/character data are never repository inputs.
3. Copy `config.example.json` to the server's expected runtime configuration path outside Git, then replace placeholders with local values. The example preserves the observed JSON key structure and data types but intentionally cannot connect until configured.
4. Bind development services to loopback unless a separate secured LAN plan is approved. Do not expose administrative or database ports publicly.
5. Start and verify the database and required server processes using the project-specific runbooks. Keep production deployment under SERVERSYSTEM ownership.

Never edit a live configuration as part of documentation work. Do not place secrets in command lines, screenshots, issue comments, or logs intended for publication.