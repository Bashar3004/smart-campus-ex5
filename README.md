# Smart Campus Parking - Exercise 5 Submission

## Team Details
* **Student 1:** Bashar Haj | 214547374
* **Student 2:** Ehsan Shbetat | 325503514
* **Group:** 10
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 3-Layer System Architecture
* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched). Provides `EnhancedServer` (Command Dispatcher), `ClientSessionManager` (Unicast / Group Push / Broadcast + automatic disconnect cleanup), `EnhancedClient` (`CompletableFuture` + `onPush`), and `MessageEnvelope` (compile-time `Serializable` enforcement).
* **Layer 3 (`parking-common`):** Pure immutable `Serializable` DTO records (`ParkingSpotDTO`, `ReserveSpotRequest`, `ReleaseSpotRequest`) and `MessageType`.
* **Layer 3 (`parking-server` + MySQL 8.0):** `SmartCampusServer` + `JdbcParkingSpotRepository` implementing `ParkingSpotRepository` (Dependency Inversion Principle) with atomic Optimistic Locking (`WHERE version = ?`).
* **Layer 3 (`parking-client`):** `ParkingClientService` + `ConsoleClientApp` (zero MySQL dependency).

## Build & Run Instructions
1. Execute `sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and reload Maven modules.
3. If your local MySQL `root` password is not `root`, set the `DB_PASSWORD` environment variable (or update `DatabaseConfig.java` locally - do not commit your password).
4. Run JUnit 5 suites: `OcsfPlusFrameworkTest`, `ParkingServerIntegrationTest` (`5/5`), and `ParkingClientServiceTest`.
5. Live demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)` followed by `2. ConsoleClient - Student 1` and `3. ConsoleClient - Student 2`.

## Implemented TODOs
| TODO | File | What was implemented |
| --- | --- | --- |
| 1 | `SmartCampusServer.handleReserveSpot` | `RESERVE_SPOT` handler: `OK` with the updated spot, or `CONFLICT` |
| 2 | `SmartCampusServer.handleReleaseSpot` | `RELEASE_SPOT` handler: `OK` with the updated spot, or `NOT_FOUND` |
| 3a | `SmartCampusServer` (both handlers) | Live `SPOT_UPDATED` push to the spot's zone group via `sendToGroup(...)` |
| 3b | `ParkingClientService.onSpotUpdated` | `client.onPush(SPOT_UPDATED, ...)` unwraps `ParkingSpotDTO` for the UI listener |
| 3c | `ParkingClientService.disconnect` | Clean disconnect via `client.disconnect()` |
| 4 | `JdbcParkingSpotRepository.reserveSpot` | Single atomic Optimistic Locking `UPDATE` (status + version condition) |
| 5 | `ParkingServerIntegrationTest.test05_...` | AI-generated authorization test, refined with a version assertion |

## Concurrency & AI Verification Summary
* **Concurrency Fix (`TODO 4`):** Replaced the vulnerable `Check-Then-Act` sequence with a single atomic conditional `UPDATE` (`SET version = version + 1 WHERE spot_id = ? AND status = 'AVAILABLE' AND version = ?`) leveraging InnoDB primary-key row locks, verified against 10 concurrent clients in `test04` (1 winner, 9 `CONFLICT`, version 1 -> 2).
* **AI Workflows:** Used AI (Qwen2.5-Coder-7B-Instruct via LM Studio) for Concurrency Code Review (`TODO 4`) and to generate the negative authorization test `test05_unauthorizedStudentCannotReleaseOthersSpot` (`TODO 5`), verified empirically in JUnit 5. The AI's suggested `UPDATE` omitted `AND status = 'AVAILABLE'` (allowing a reserved spot to be overwritten with the current version) and suggested re-adding an existing `version` column; both were caught in review and not applied.

## Verification Checklist
- [x] `OcsfPlusFrameworkTest` (`braude-ocsf-plus`) - PASSED
- [x] `ParkingServerIntegrationTest` (`test01`..`test05`, including AI-generated authorization test) - PASSED
- [x] `ParkingClientServiceTest` (`parking-client`, no MySQL) - PASSED
