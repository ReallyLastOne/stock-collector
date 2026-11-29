# stock-collector

A headless plain Java application (the `application` Gradle plugin), built into a runnable fat jar. It ingests live trades from Finnhub over a websocket into its own TimescaleDB instance, with leader-elected writing and statistics jobs.

- Feature-first flat packages: `trade`, `finnhub`, `statistics`, `common` (infra helpers: `ConnectionPool`, `SimpleDataSource`), plus the root package for `Main` and `Registry`.
- A `Gateway` class does the raw JDBC for its feature: `@RequiredArgsConstructor @Slf4j`, SQL as `private static final String` constants, a batched `PreparedStatement` with an explicit transaction (`connection.setAutoCommit(false)` / `commit()` / `rollback()`), or a `CallableStatement` for a stored procedure `CALL`:
  ```java
  private static final String CALL_CALCULATE_TRADE_STATISTICS =
          "CALL calculate_trade_statistics(?, ?)";

  public void calculateTradeStatistics(long startMillis, long endMillis) {
      try (Connection connection = dataSource.getConnection();
              CallableStatement stmt = connection.prepareCall(CALL_CALCULATE_TRADE_STATISTICS)) {
          stmt.setLong(1, startMillis);
          stmt.setLong(2, endMillis);
          stmt.execute();
      } catch (SQLException e) {
          log.error("Error calculating trade statistics", e);
      }
  }
  ```
- A `Job` class implements `Runnable`, `@RequiredArgsConstructor`, and checks `leadershipService.amILeader()` before doing privileged work:
  ```java
  @RequiredArgsConstructor
  public class CalculateStatisticsJob implements Runnable {
      private final StatisticsGateway statisticsGateway;
      private final LeadershipService leadershipService;

      @Override
      public void run() {
          if (!leadershipService.amILeader()) {
              return;
          }
          ...
      }
  }
  ```
- Leader election comes directly from `leader-election-lib`: `Main` constructs `new LeadershipServiceImpl(new SimpleDataSource(url, username, password), appId, timeoutMs)` itself and schedules the library's own `AcquireLeadershipJob`.
- `Main` reads configuration from environment variables with defaults (`System.getenv().getOrDefault(...)`), validates the required ones with `Objects.requireNonNull`, wires every `Gateway`/`Job`/client by hand into `Registry`, and schedules each `Job` on one shared `ScheduledExecutorService`.
- `Registry` is a static holder: `@Getter @Setter` on each individual `static` field, since Lombok's class-level annotations generate accessors for instance fields, not `static` ones.
- A constructor doing real work beyond field assignment (e.g. `FinnhubWebSocketClient` calling `super(serverUri)` and `setConnectionLostTimeout(-1)`) is hand-written, kept alongside `@Slf4j` on the class.
- Tests are plain JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`), verifying a `Job`'s leadership gate (one test per leader/non-leader branch) and a `Gateway`/`Writer`'s behavior. `src/test/resources/mockito-extensions/org.mockito.plugins.MockMaker` contains `mock-maker-subclass`, needed to mock JDBC interfaces directly.
- Dependencies and their versions come from the shared `version-catalog` project, resolved the same way as in `auth` (`catalog-version.txt` pins the version in `settings.gradle`).
- Every file created or modified is staged with `git add` as part of the same change.
