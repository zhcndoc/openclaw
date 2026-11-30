---
summary: "通过 diagnostics-prometheus 插件将 OpenClaw 诊断指标导出为 Prometheus 文本指标"
title: "Prometheus 指标"
sidebarTitle: "Prometheus"
read_when:
  - "你希望 Prometheus、Grafana、VictoriaMetrics 或其他抓取器收集 OpenClaw Gateway 指标"
  - "你需要用于仪表盘或告警的 Prometheus 指标名称和标签策略"
  - "你希望在不运行 OpenTelemetry collector 的情况下获取指标"
---

OpenClaw 可以通过官方的 `diagnostics-prometheus` 插件公开诊断指标。它会监听受信任的诊断以及内部标记、由 dispatcher 拥有的诊断事件（队列、内存和会话恢复信号），并在以下地址渲染 Prometheus 文本端点：

```text
GET /api/diagnostics/prometheus
```

Content type 为 `text/plain; version=0.0.4; charset=utf-8`，即标准的 Prometheus 展现格式。

Worker queue depths, wait times, and request durations are aggregated directly
from worker observations. Metrics collection does not enable per-request
diagnostic events; explicit diagnostic subscribers still receive those events.

<Warning>
该路由使用网关身份验证（操作员范围、可信操作员表面），并要求调用者的有效范围包括 `operator.read`（由 `operator.write` 或 `operator.admin` 隐含）。请勿将其公开为未经身份验证的公共 `/metrics` 端点。通过与其他操作员 API 使用的相同身份验证路径来抓取它。
</Warning>

关于 traces、logs、OTLP push 以及 OpenTelemetry GenAI 语义属性，请参见 [OpenTelemetry 导出](/gateway/opentelemetry)。

## <a id="quick-start"></a> 快速开始

<Steps>
  <Step id="install-the-plugin" title="安装插件">
    ```bash
    openclaw plugins install @openclaw/diagnostics-prometheus
    ```
  </Step>
  <Step id="enable-the-plugin" title="启用插件">
    <Tabs>
      <Tab id="config" title="配置">
        ```json5
        {
          plugins: {
            allow: ["diagnostics-prometheus"],
            entries: {
              "diagnostics-prometheus": { enabled: true },
            },
          },
          diagnostics: {
            enabled: true,
          },
        }
        ```
      </Tab>
      <Tab title="CLI">
        ```bash
        openclaw plugins enable diagnostics-prometheus
        ```
      </Tab>
    </Tabs>
  </Step>
  <Step id="restart-the-gateway" title="重新启动网关">
    HTTP 路由会在插件启动时注册，因此启用后请重新加载。

    ```bash
    openclaw gateway restart
    ```

  </Step>
  <Step id="scrape-the-protected-route" title="抓取受保护的路由">
    发送与你的 operator 客户端相同的 gateway 认证：

    ```bash
    curl -H "Authorization: Bearer $OPENCLAW_GATEWAY_TOKEN" \
      http://127.0.0.1:18789/api/diagnostics/prometheus
    ```

  </Step>
  <Step id="wire-prometheus" title="电线 Prometheus">
    ```yaml
    # prometheus.yml
    scrape_configs:
      - job_name: openclaw
        scrape_interval: 30s
        metrics_path: /api/diagnostics/prometheus
        authorization:
          credentials_file: /etc/prometheus/openclaw-gateway-token
        static_configs:
          - targets: ["openclaw-gateway:18789"]
    ```
  </Step>
</Steps>

<Note>
`diagnostics.enabled` 默认为 `true`；仅在严格约束的环境中将其设置为 `false`。当导出器启动时为 `false` 时，插件仍会注册 HTTP 路由，但不会记录诊断事件或运行时标识，因此响应为空。
</Note>

## <a id="metrics-exported"></a> 导出的指标

| 指标                                                    | 类型      | 标签                                                                                    |
| --------------------------------------------------------- | --------- | ----------------------------------------------------------------------------------------- |
| `openclaw_gateway_build_info`                             | 测量     | `process_instance_id`，可选`build_id`                                                |
| `openclaw_gateway_http_cancelled_total`                   | 柜台   | `source` (`client` or `shutdown`)                                                         |
| `openclaw_control_ui_document_duration_seconds`           | histogram | `stage`                                                                                   |
| `openclaw_gc_duration_seconds`                            | 直方图 | `kind`, `thread`                                                                          |
| `openclaw_gateway_rpc_requests_total`                     | 柜台   | `method`                                                                                  |
| `openclaw_gateway_rpc_client_requests_total`              | counter   | `method`, `client_kind`                                                                   |
| `openclaw_models_list_requests_total`                     | counter   | `source`, `view`, `scope`                                                                 |
| `openclaw_sessions_list_requests_total`                   | 柜台   | `client_kind`, `source`, `caller_source`, `row_mode`, `filter`                            |
| `openclaw_sessions_list_response_bytes_total`             | counter   | `client_kind`, `source`, `caller_source`, `row_mode`, `filter`, `rows_outcome`            |
| `openclaw_sessions_list_baseline_retirements_total`       | counter   | `cause`                                                                                   |
| `openclaw_sessions_list_base_misses_total`                | counter   | `reason`                                                                                  |
| `openclaw_chat_history_requests_total`                    | counter   | `client_kind`, `source`, `shape`, `limit_bucket`, `outcome`                               |
| `openclaw_chat_history_response_bytes_total`              | counter   | `client_kind`, `source`, `shape`, `limit_bucket`, `outcome`                               |
| `openclaw_cron_list_requests_total`                       | counter   | `source`, `scope`, `compact`, `page`                                                      |
| `openclaw_gateway_rpc_first_response_seconds`             | 直方图 | `method`                                                                                  |
| `openclaw_gateway_rpc_response_bytes`                     | 直方图 | `method`                                                                                  |
| `openclaw_gateway_ws_events_total`                        | counter   | `event`                                                                                   |
| `openclaw_gateway_ws_session_event_frames_total`          | counter   | `event`, `reason`, `delivery`                                                             |
| `openclaw_gateway_ws_session_event_bytes_total`           | counter   | `event`, `reason`, `delivery`                                                             |
| `openclaw_gateway_ws_event_bytes_total`                   | counter   | `event`                                                                                   |
| `openclaw_gateway_ws_event_wire_bytes_total`              | counter   | `event`                                                                                   |
| `openclaw_gateway_ws_event_frame_bytes`                   | counter   | `event`, `le`                                                                             |
| `openclaw_gateway_ws_presence_frames_total`               | counter   | `mode`                                                                                    |
| `openclaw_gateway_ws_presence_bytes_total`                | counter   | `mode`                                                                                    |
| `openclaw_gateway_ws_operator_connections`                | gauge     | none                                                                                      |
| `openclaw_gateway_rpc_handler_heap_delta_bytes`           | 直方图 | `method`                                                                                  |
| `openclaw_gateway_rpc_handler_heap_delta_exclusive_total` | 柜台   | `method`                                                                                  |
| `openclaw_gateway_rpc_handler_seconds`                    | 直方图 | `method`                                                                                  |
| `openclaw_gateway_rpc_admission_seconds`                  | 直方图 | `method`                                                                                  |
| `openclaw_gateway_rpc_queue_wait_seconds`                 | 直方图 | `method`                                                                                  |
| `openclaw_chat_send_phase_seconds`                        | 直方图 | `phase`, `stage` (`request`, `startup`, `steer`, or `queued`)                             |
| `openclaw_diff_stage_seconds`                             | histogram | `method`, `stage`, `outcome`                                                              |
| `openclaw_diff_cache_misses_total`                        | counter   | `method`, `reason`                                                                        |
| `openclaw_gateway_rpc_stage_seconds`                      | 直方图 | `method`, `phase`                                                                         |
| `openclaw_gateway_rpc_stage_thread_cpu_seconds`           | 直方图 | `method`, `phase`                                                                         |
| `openclaw_worktree_preparation_seconds`                   | 直方图 | `kind`, `template`, `outcome`, `phase`                                                    |
| `openclaw_gateway_rpc_outcomes_total`                     | 柜台   | `phase`, `outcome`                                                                        |
| `openclaw_run_completed_total`                            | 柜台   | `channel`, `model`, `outcome`, `provider`, `trigger`                                      |
| `openclaw_run_duration_seconds`                           | 直方图 | `channel`, `model`, `outcome`, `provider`, `trigger`                                      |
| `openclaw_secret_egress_requests_total`                   | 柜台   | `outcome`, `substituted`                                                                  |
| `openclaw_tool_catalog_total`                             | 柜台   | `mode`, `source`                                                                          |
| `openclaw_tool_catalog_tools_total`                       | 柜台   | `mode`, `source`                                                                          |
| `openclaw_model_call_total`                               | 柜台   | `api`, `error_category`, `model`, `observation_unit`, `outcome`, `provider`, `transport`  |
| `openclaw_model_call_duration_seconds`                    | 直方图 | `api`, `error_category`, `model`, `observation_unit`, `outcome`, `provider`, `transport`  |
| `openclaw_model_failover_total`                           | 柜台   | `from_model`, `from_provider`, `lane`, `reason`, `suspended`, `to_model`, `to_provider`   |
| `openclaw_model_tokens_total`                             | 柜台   | `agent`, `channel`, `model`, `provider`, `token_type`                                     |
| `openclaw_gen_ai_client_token_usage`                      | 直方图 | `model`, `provider`, `token_type`                                                         |
| `openclaw_model_cost_usd_total`                           | 柜台   | `agent`, `channel`, `model`, `provider`                                                   |
| `openclaw_model_usage_duration_seconds`                   | 直方图 | `agent`, `channel`, `model`, `provider`                                                   |
| `openclaw_skill_used_total`                               | 柜台   | `activation`, `agent`, `skill`, `source`                                                  |
| `openclaw_tool_execution_total`                           | 柜台   | `error_category`, `outcome`, `params_kind`, `tool`, `tool_owner`, `tool_source`           |
| `openclaw_tool_execution_duration_seconds`                | 直方图 | `error_category`, `outcome`, `params_kind`, `tool`, `tool_owner`, `tool_source`           |
| `openclaw_tool_execution_blocked_total`                   | 柜台   | `denied_reason`, `params_kind`, `tool`, `tool_owner`, `tool_source`                       |
| `openclaw_harness_run_total`                              | 柜台   | `channel`, `error_category`, `harness`, `model`, `outcome`, `phase`, `plugin`, `provider` |
| `openclaw_harness_run_duration_seconds`                   | 直方图 | `channel`, `error_category`, `harness`, `model`, `outcome`, `phase`, `plugin`, `provider` |
| `openclaw_webhook_received_total`                         | 柜台   | `channel`, `webhook`                                                                      |
| `openclaw_webhook_error_total`                            | 柜台   | `channel`, `webhook`                                                                      |
| `openclaw_webhook_duration_seconds`                       | 直方图 | `channel`, `webhook`                                                                      |
| `openclaw_message_received_total`                         | 柜台   | `channel`, `source`                                                                       |
| `openclaw_message_dispatch_started_total`                 | 柜台   | `channel`, `source`                                                                       |
| `openclaw_message_dispatch_completed_total`               | 柜台   | `channel`, `outcome`, `reason`, `source`                                                  |
| `openclaw_message_dispatch_duration_seconds`              | 直方图 | `channel`, `outcome`, `reason`, `source`                                                  |
| `openclaw_message_processed_total`                        | 柜台   | `channel`, `outcome`, `reason`                                                            |
| `openclaw_message_processed_duration_seconds`             | 直方图 | `channel`, `outcome`, `reason`                                                            |
| `openclaw_message_delivery_started_total`                 | 柜台   | `channel`, `delivery_kind`                                                                |
| `openclaw_message_delivery_total`                         | 柜台   | `channel`, `delivery_kind`, `error_category`, `outcome`                                   |
| `openclaw_message_delivery_duration_seconds`              | 直方图 | `channel`, `delivery_kind`, `error_category`, `outcome`                                   |
| `openclaw_talk_event_total`                               | 柜台   | `brain`, `event_type`, `mode`, `provider`, `transport`                                    |
| `openclaw_talk_event_duration_seconds`                    | 直方图 | `brain`, `event_type`, `mode`, `provider`, `transport`                                    |
| `openclaw_talk_audio_bytes`                               | 直方图 | `brain`, `event_type`, `mode`, `provider`, `transport`                                    |
| `openclaw_queue_lane_size`                                | 测量     | `lane`                                                                                    |
| `openclaw_queue_lane_wait_seconds`                        | 直方图 | `lane`                                                                                    |
| `openclaw_session_state_total`                            | 柜台   | `reason`, `state`                                                                         |
| `openclaw_sessions_active`                                | 测量     | `state` (`running`, `queued`)                                                             |
| `openclaw_gateway_active_work`                            | 测量     | `kind` (`agentRuns`, `chatRuns`, `queuedTurns`)                                           |
| `openclaw_session_queue_depth`                            | 测量     | `state`                                                                                   |
| `openclaw_session_turn_created_total`                     | 柜台   | `agent`, `channel`, `trigger`                                                             |
| `openclaw_session_stuck_total`                            | 柜台   | `reason`, `state`                                                                         |
| `openclaw_session_stuck_age_seconds`                      | 直方图 | `reason`, `state`                                                                         |
| `openclaw_session_recovery_total`                         | 柜台   | `action`, `active_work_kind`, `state`, `status`                                           |
| `openclaw_session_recovery_age_seconds`                   | 直方图 | `action`, `active_work_kind`, `state`, `status`                                           |
| `openclaw_gateway_event_loop_delay_max_seconds`           | 直方图 | 无                                                                                      |
| `openclaw_gateway_event_loop_observed_seconds_total`      | 柜台   | 无                                                                                      |
| `openclaw_gateway_main_thread_stall_seconds`              | histogram | `task`                                                                                    |
| `openclaw_gateway_main_thread_stalls_dropped_total`       | counter   | none                                                                                      |
| `openclaw_liveness_warning_total`                         | 柜台   | `reason`                                                                                  |
| `openclaw_liveness_sessions`                              | 测量     | `state`                                                                                   |
| `openclaw_liveness_event_loop_delay_p99_seconds`          | 直方图 | `reason`                                                                                  |
| `openclaw_liveness_event_loop_delay_max_seconds`          | 直方图 | `reason`                                                                                  |
| `openclaw_liveness_event_loop_utilization_ratio`          | 直方图 | `reason`                                                                                  |
| `openclaw_liveness_cpu_core_ratio`                        | 直方图 | `reason`                                                                                  |
| `openclaw_payload_large_total`                            | 柜台   | `action`, `channel`, `plugin`, `reason`, `surface`                                        |
| `openclaw_payload_large_bytes`                            | 直方图 | `action`, `channel`, `plugin`, `reason`, `surface`                                        |
| `openclaw_memory_bytes`                                   | 测量     | `kind`                                                                                    |
| `openclaw_process_anonymous_memory_bytes`                 | gauge     | `kind` (`rss`, `swap`)                                                                    |
| `openclaw_heap_space_bytes`                               | 测量     | `space`, `stat`                                                                           |
| `openclaw_worker_count`                                   | 测量     | 无（聚合），`script`                                                                |
| `openclaw_worker_queue_depth`                             | 测量     | `kind`                                                                                    |
| `openclaw_worker_queue_wait_seconds`                      | 直方图 | `kind`, `request_class`                                                                   |
| `openclaw_worker_request_seconds`                         | 直方图 | `kind`, `request_class`                                                                   |
| `openclaw_sqlite_reader_operations_total`                 | counter   | `reader_operation`                                                                        |
| `openclaw_sqlite_reader_read_bytes_total`                 | counter   | `reader_operation`                                                                        |
| `openclaw_worker_heap_sampled_count`                      | 测量     | 无（聚合），`script`                                                                |
| `openclaw_worker_heap_used_bytes`                         | 测量     | `script`                                                                                  |
| `openclaw_worker_heap_used_high_water_bytes`              | gauge     | `worker_class`, `script`                                                                  |
| `openclaw_worker_tasks_completed_total`                   | counter   | `worker_class`, `script`                                                                  |
| `openclaw_worker_gc_duration_seconds_total`               | counter   | `worker_class`, `script`, `kind`                                                          |
| `openclaw_worker_gc_collections_total`                    | counter   | `worker_class`, `script`, `kind`                                                          |
| `openclaw_worker_gc_reclaimed_bytes_total`                | counter   | `worker_class`, `script`, `kind`                                                          |
| `openclaw_worker_heap_space_used_bytes`                   | gauge     | `script`, `space`                                                                         |
| `openclaw_worker_external_bytes`                          | 测量     | `script`                                                                                  |
| `openclaw_worker_array_buffers_bytes`                     | 测量     | `script`                                                                                  |
| `openclaw_code_mode_worker_memory_bytes`                  | 测量     | `slot`, `kind` (`external`, `array_buffers`)                                              |
| `openclaw_worker_started_total`                           | 柜台   | `script`                                                                                  |
| `openclaw_worker_retired_total`                           | 柜台   | `script`, `reason`                                                                        |
| `openclaw_worker_messages_total`                          | 柜台   | `kind`, `direction`                                                                       |
| `openclaw_session_row_selections_total`                   | counter   | `kind`, `task`                                                                            |
| `openclaw_session_row_selection_rows_total`               | counter   | `kind`, `task`                                                                            |
| `openclaw_session_row_selection_resets_total`             | counter   | none                                                                                      |
| `openclaw_session_row_partition_cache_total`              | counter   | `task`, `outcome`                                                                         |
| `openclaw_session_row_partition_revisions_total`          | counter   | `reason`                                                                                  |
| `openclaw_worker_message_payload_bytes_total`             | counter   | `kind`, `direction`, `request_class` (SQLite and authority)                               |
| `openclaw_worker_message_unmeasured_total`                | 柜台   | `kind`, `direction`                                                                       |
| `openclaw_worker_authority_component_sampled_bytes_total` | counter   | `request_class`, `component`                                                              |
| `openclaw_worker_authority_component_samples_total`       | counter   | `request_class`, `component`, `result`                                                    |
| `openclaw_child_process_spawn_total`                      | 柜台   | `family`, `operation`                                                                     |
| `openclaw_memory_rss_bytes`                               | 直方图 | 无                                                                                      |
| `openclaw_memory_pressure_total`                          | 柜台   | `level`, `reason`                                                                         |
| `openclaw_telemetry_exporter_total`                       | 柜台   | `exporter`, `reason`, `signal`, `status`                                                  |
| `openclaw_prometheus_family_series_dropped_total`         | counter   | `family` (fixed metric-name catalog)                                                      |
| `openclaw_prometheus_series_dropped_total`                | 柜台   | 无                                                                                      |
| `openclaw_diagnostic_async_queue_dropped_total`           | 柜台   | `drop_class`                                                                              |
| `openclaw_diagnostic_async_queue_length`                  | 测量     | 无                                                                                      |

On Linux, `openclaw_process_anonymous_memory_bytes` reports `RssAnon` as `kind="rss"`
and `VmSwap` as `kind="swap"` from `/proc/self/status`, converted to bytes. The
existing diagnostic heartbeat reads these counters asynchronously. They include
managed heaps and buffers; they do not measure total native or allocator memory.
`VmSwap` excludes shared-memory swap. Unavailable counters are omitted, including
when a later read fails, rather than reported as zero or retained from an older
sample. Other platforms do not expose these gauges. OpenClaw does not currently
expose a total SQLite or jemalloc allocation counter.

On Linux, `openclaw_sqlite_reader_read_bytes_total` sums physical storage reads
from `/proc/thread-self/io` across outer reader operations, including reads below
the 64 MiB heavy-reader log threshold. `openclaw_sqlite_reader_operations_total`
counts completed operations with valid before/after measurements, including
failures and zero-byte reads. Nested readers count once under their outer
operation. Usage operations distinguish `sessions.usage.refresh`, `summary`,
`overview`, `sessions`, and `inventory` suffixes.

Transcript hydration uses `sessions.transcript-hydration.<caller>` with fixed
caller names, including `model-open`, `cron-model`, `subagent-model`,
`model-reload`, `compaction`, `preview`, and `export`. Sum this prefix to compare
with the former `sessions.transcript-hydration` total. Reused actor snapshots
and followers sharing an in-flight hydration do not add reader operations;
the dispatched read is attributed to its initiating caller. Chat history and
message subscriptions use separate history operations.

These process-lifetime totals include retired direct reader workers and travel
with the existing diagnostic memory samples. The label uses internal operation
names, capped at 256 plus `other`; paths and session identities are excluded.
The diagnostic sample retains these totals; each reader metric family can retain
all 257 labels under the shared total cap and reports omitted series through
`openclaw_prometheus_family_series_dropped_total`. Unavailable measurements are
omitted. These counters cover physical reads on
the reader thread during the operation, not logical SQLite pager reads, main
thread reads, libuv filesystem workers, or all process I/O.

SQLite `sqlite_request`, `sqlite_reply`, and `authority` payload byte series add
`request_class` from the owning writer job, using the same closed vocabulary as
`openclaw_worker_request_seconds{kind="sqlite_writer"}`. Unknown or unattributed
classes use `other`; continuation frames and private admission-port commit and
settlement receipts keep their job's class. Other message kinds and the
message-count/unmeasured-count metrics retain their existing labels.
No payload decoding or extra serialization is performed for attribution.
Local workspace requests use the fixed `localWorkspace.*` operation names, such as
`localWorkspace.prepare` and `localWorkspace.mutate`, so pack preparation and
checkpoint publication can be measured separately. Unknown suffixes remain grouped
under `localWorkspace`; workspace IDs and paths never become labels.

```promql
# Known SQLite request payload MB/min by bounded request class
sum by (request_class) (
  rate(openclaw_worker_message_payload_bytes_total{kind="sqlite_request",direction="to_worker"}[5m])
) * 60 / 1e6

# Known authority receipt payload MB/min by bounded request class
sum by (request_class) (
  rate(openclaw_worker_message_payload_bytes_total{kind="authority",direction="from_worker"}[5m])
) * 60 / 1e6
```

Worker message counters describe posts and receives on Gateway main-thread worker transports,
with `direction="to_worker"` or `direction="from_worker"`. The fixed `kind` labels
separate SQLite requests and replies, task inputs and replies, task requests,
notifications, consumption receipts, admission, authority, resources, lifecycle,
memory, realtime, and other messages. Totals survive worker retirement and are
published with memory samples. Posts queued on a worker-bound port count when
accepted by the port, even if cancellation later prevents handing that port to a
worker. These counters describe transport work, not confirmed delivery.
Retained-worker `ref()` and `unref()` update host-owned process liveness locally;
they do not send lifecycle messages to the supervisor. Active work, pending
samples, and unfinished native cleanup still keep the host alive.

有效负载字节使用现有的编码缓冲区大小或廉价的所有者估计；它们排除了传输框架，并且不测量结构化克隆分配。提交收据重用其已计算的序列化事实大小。内存报告计数数字堆计数器和 GC 持续时间； GC 种类标签和对象信封不包括在内。权限包括transaction/commit的准入和结算，而不仅仅是授权检查；任意承认的事实仍然无法衡量。没有已知大小的对象图会增加 `openclaw_worker_message_unmeasured_total`，而不是显示为测量的零字节消息。在得出结论之前将字节排名与此覆盖计数器进行比较；嵌套的工作线程到工作线程的流量不会跨越主线程边界。

Actor authority component counters independently sample each complete operation
with probability 1/128, grouped by fixed `session.actor.*` request class. They include native admission facts
that have no `payloadBytes` and therefore remain absent from the older payload byte
counter. The older counter is unchanged: do not add it to the sampled series.
Only numbers and fixed labels are retained; sampling does not change worker frames.

Components partition V8-serialized facts using marginal removal sizes:
`admission_entry` removes the snapshot's full entry; `admission_other` includes
references and all remaining admission facts. `receipt_entry` removes the postimage
entry and the complete entry-metadata receipts (including their small envelopes).
`receipt_events` then removes appended events and transcript authority receipts.
`receipt_value` then removes the phase result and transcript append result, including
reloads, initial entries and model prompt projections; `receipt_other` includes
everything left. Shared objects belong to the last component still referencing
them. Native cloning can change V8 array encoding sizes, so each receipt remainder
is capped at the previous remainder. Attribution is approximate, but receipt
components sum exactly to the worker-recorded `payloadBytes` (zero total-byte
error). Port, decision-cell and transport framing bytes are excluded. This is byte
attribution, not structured-clone allocation. If serialization fails, the known
receipt total goes to `receipt_other` and its component samples increment
`result="unmeasured"`. Unsupported admission facts without a known size still
contribute no bytes.

For ordinary appends with one committed receipt, divide each component's sampled
bytes by receipt samples to estimate bytes per append (including all admission
frames in each sampled operation):

```promql
sum by (component) (
  rate(openclaw_worker_authority_component_sampled_bytes_total{request_class="session.actor.appendTranscriptEvent"}[15m])
)
/
scalar(sum(rate(openclaw_worker_authority_component_samples_total{request_class="session.actor.appendTranscriptEvent",component="receipt_other"}[15m])))
```

Check sample counts and unmeasured samples before interpreting a short window.
Rejected admissions can contribute bytes without a receipt; oversized transferred
outcomes appear under admission-other rather than decoded receipt components.
Independent sampling avoids aliasing alternating user/assistant appends; use longer
windows when sample counts are low.

具有访问器或只读方法的外部 Worker 实例或不可扩展的实例保留 CPU 和生命周期跟踪，但排除每条消息的流量。检测不会取代那些受保护的方法。

Session-row selection counters report successful resident selections and returned
rows before federation and visibility filtering. `kind` is `broad`, `agent`,
`store`, `exact`, `session-id`, `parent`, or `running-candidate`. The bounded `task`
labels are `sessions.list`, `sessions.subscribe`, `sessions.catalog.list`, `sessions.resolve`,
`sessions.usage`, `status`, `task-pr-lineage`, `control-ui-pr`, and `other`. The task is the enclosing
instrumented operation, not necessarily the original cause of background work;
detached work without a recognized task is `other`. No session or agent identities
are exported. `openclaw_session_row_selection_resets_total` counts broad selection
invalidations, including topology replacement and projection disposal. These
process-lifetime totals travel with periodic memory samples; scrapes do not select
rows, and repeated samples do not increase the counters.

`openclaw_session_row_partition_cache_total` counts nonempty retained-partition
lookups with `outcome="hit"` or `outcome="miss"`, using the same bounded task
labels. Queries that bypass partition retention and complete cached selections
do not perform lookups. `openclaw_session_row_partition_revisions_total` counts
revisions minted when an existing partition's selected winner changes; initial
partition creation is excluded. Its `reason` is the synchronous internal publication
scope: `metadata`, `automation`, `run-state`, `transcript`, `acp`, or `other`.
Deferred preparation and changes outside that boundary use `other`; the label
does not infer an outgoing `sessions.changed` reason. Cron-binding broadcasts
have their own event-reason bucket in the WebSocket event counters. A miss can
also follow view eviction, expiry, or invalidation, so misses do not imply the
same number of winner changes.

对于模型调用指标，`observation_unit="request"` 测量一个可观察的提供者请求。 `observation_unit="turn"` 测量可以包含多个隐藏提供者请求的合成 Claude Code 或 Codex CLI 代理轮次。比较延迟时将这些系列分开。

网关 RPC 指标涵盖有效的经过身份验证的 WebSocket 请求，包括后续拒绝。 `first_response` 通过发送方接受的第一帧测量接收；不可用或被抑制的发送没有持续时间样本。 `handler` 通过 return 或 throw 测量实际处理程序调用，`admission` 通过该调用测量接收。 `queue_wait` 仅测量操作员请求启动队列等待，与 command/session 通道指标分开。它们测量的是经过的时间，而不是 CPU 时间。处理程序返回后的早期确认和响应与已完成的代理工作不同。请参见 [Gateway RPC 时序语义](/gateway/opentelemetry#gateway-rpc)。

`openclaw_gateway_ws_events_total` counts outbound event frames accepted by the
sender, once per socket, so a broadcast to ten sockets counts ten frames.
`openclaw_gateway_ws_event_bytes_total` sums the encoded UTF-8 bytes of those full
JSON frames before WebSocket framing or compression. Neither counter proves
client receipt. Their only label is `event`: a known protocol event name, such as
`chat` or `sessions.changed`, or `other` for an unrecognized name. No payload,
session, user, or connection identifiers are exported. The
`openclaw_gateway_ws_operator_connections` gauge reports connected authenticated
operator sockets without labels. Event counters reach Prometheus directly at flush,
without allocating diagnostic event snapshots. Explicit diagnostic subscribers,
including OpenTelemetry metrics, still receive queued snapshots. Connection counts
use the bounded diagnostic queue; all metrics share the exporter series cap.
Event observations are batched
by event name within one event-loop turn while preserving per-socket frame and
byte totals. Connection counts update on
connect/disconnect and refresh every 30 seconds so a late-starting exporter or
dropped snapshot can recover.

`openclaw_gateway_ws_event_wire_bytes_total{event}` sums payload bytes actually
handed to the socket after the codec: deflated payload length when compressed,
raw length otherwise. It excludes WebSocket, TLS, and TCP headers and does not
prove client receipt. The codec can report completion after raw-frame acceptance;
direct local delivery contributes its raw payload size. Manual diagnostic
observations without a wire size do not fabricate a wire-byte measurement.

`openclaw_gateway_ws_event_frame_bytes{event,le}` contains cumulative counts of
accepted raw event frames, with byte-size upper bounds `256`, `512`, `1024`,
`2048`, `4096`, `8192`, `16384`, `65536`, and `+Inf`. Each frame increments all
matching bounds. This is a bounded bucket counter, not a histogram family: use
the metric name directly with `histogram_quantile`, without a `_bucket` suffix.

`openclaw_gateway_ws_presence_frames_total{mode}` and
`openclaw_gateway_ws_presence_bytes_total{mode}` split presence traffic by
`delta`, `reset` (full snapshots for capable clients), and `legacy` (full frames
without delta negotiation). They count the same accepted per-socket frames and
encoded bytes as the aggregate counters.

`openclaw_gateway_ws_session_event_frames_total` and
`openclaw_gateway_ws_session_event_bytes_total` attribute session event traffic
using the same per-socket frames and bytes as the aggregate counters.

The session counters use `event`, `reason`, and `delivery`. `event` is only
`sessions.changed` or `session.message`. For `sessions.changed`, `reason` is the
producer's reason (or lifecycle phase when no reason is present):
`abort`, `activity-summary`, `agent.input.settled`, `agent.run.started`,
`archive`, `board`, `branch-switch`, `chat.dispatch-error`, `chat.title`,
`cleanup`, `compact`, `create`, `cron-continuation`, `delete`, `dispatch`,
`fork`, `github-publication`, `goal`, `groups`, `involvement`, `move`, `new`,
`owner`, `participants`, `patch`, `placement`, `plugin-patch`, `progress-card-reset`,
`project`, `reclaim`, `recovery`, `reset`, `rewind`, `run-capacity`, `send`,
`sharing`, `steer`, `subagent-status`, `swarm-note`, `title`, `unarchive`,
`update`, `updated`, `worker-disk-space`, and `worker-runtime-install`.
Lifecycle phases are `start`, `model`, `end`, `error`, and `message`.
For `session.message`, `reason` is the message role: `user`, `assistant`, `system`,
`developer`, `tool`, or `toolResult`; an absent role uses `message`.
Unknown reasons, phases, and roles use `other`.
`delivery="subscribed"` means the recipient holds an exact
`sessions.messages.subscribe` subscription for that session, including its
producer-resolved alias; all other recipients use `delivery="roster"`.
This describes subscription membership, not whether a tab is visible or a peer
acknowledged receipt. Keyless roster invalidations use `roster`.
The counters reuse the existing encoded byte length without serializing again,
and batch by label set within the same event-loop turn. No message content,
IDs, or session keys enter the labels. Existing event counter labels stay unchanged.

连接的客户端请求帧通过验证后开始接收。这些计时不包括 CLI 启动、本地诊断、connection/authentication 设置以及请求分派之前的事件循环延迟。直方图记录已完成的观察结果：未完成的处理程序还没有处理程序持续时间样本。在调查超时时比较请求计数、完成的计时和事件循环观察结果；仅低处理程序延迟并不能建立响应式客户端路径。

RPC 方法标签包含准确的核心和注册插件方法名称，`other` 表示未注册的请求，`unknown` 表示无法识别的专用工作 RPC。在收到请求时检查目录成员资格，因此插件注册表替换会影响后续请求，而无需单独的标签缓存。

`openclaw_gateway_rpc_client_requests_total` attributes all RPC methods using a
coarse handshake `client_kind`: `control-ui` (Control UI, WebChat UI, browser
copilot), `macos`, `ios` (including watchOS), `android`, `cli` (including TUI),
`node` (node hosts and workers), or `other`. The eighth bucket, `plugin`, is
reserved: generic `gateway-client` connections cannot reliably identify plugins,
and in-process plugin dispatch inherits its authenticated caller's identity.
Pre-authentication `connect` requests and other missing identities use `other`. This is diagnostic self-identification, never authorization.

The counter includes server-dispatched requests on behalf of a connection, such
as its initial model snapshot; use the dedicated list counters' `source` label
below to separate those from wire requests. No device IDs, display names,
platform strings, or request values become labels. There is no generic request
reason in the current protocol, so no `trigger` label is emitted; `cron.list`'s
`trigger` parameter filters job types and does not identify why a client fetched.

The budget is at most **8 additional samples and scrape series per method**,
created only for observed kinds and subject to the shared 16,576-sample cap.
Existing method-only counters and timing histograms keep their labels and bucket
counts. To attribute polling, use:

```promql
sum by (method, client_kind) (
  rate(openclaw_gateway_rpc_client_requests_total{method=~"cron.list|models.list"}[5m])
)
```

`openclaw_models_list_requests_total` attributes catalog reads to `source`, `view`,
and `scope`, with at most 40 label combinations. `source="wire"` identifies client
request frames; `source="internal"` identifies server-dispatched requests,
including the connection's initial model snapshot. `view` is `default`,
`configured`, `provider-config`, `all`, or `other` for an invalid value. `scope`
records parameter presence: `session`, then `auth-profile`, then `agent`, or
`global` when none is supplied. Counts include later-rejected requests; scope
does not describe the authorized result. No agent, session, profile, connection,
user-agent, or display-name values are exported.

The former `client_kind`, `refresh`, and `prepared_only` labels are omitted to
keep the combination count within the unchanged exporter budget. Update queries
that select these labels. Use `openclaw_gateway_rpc_client_requests_total` with
`method="models.list"` for client attribution; detailed request-shape facts remain
in diagnostic events. The method-only request counter and timing histograms
retain their existing labels.

`openclaw_sessions_list_requests_total` records the canonical handshake
`client_kind` and the same `source` attribution for session reads. `caller_source` records the protocol's bounded
caller tag (`sidebar`, `dashboard`, `activity`, `sessions-page`, `chat-pane`,
`agent-roster`, `command-palette`, or `skill-workshop`); missing or unknown tags
become `unspecified`. `row_mode` is `full` when omitted, `compact`, `dashboard`,
`sidebar`, or `other` for an invalid value. `filter` records the first matching
primary filter family: `search`, `children` (`spawnedBy`), `owner` (`ownerId`),
`involving` (`involvingMe=true`, `involvingProfileId`, or `profileRelation`),
`active` (`activeOnly=true` or `activeMinutes`), or `general` when none applies.
Other selection and presentation options do not add labels. Counts include
later-rejected requests and export no filter values, limits, offsets, or revision
tokens. Each observed combination uses one sample in the existing shared cap.

`openclaw_sessions_list_response_bytes_total` reuses these labels and adds
`rows_outcome`: `unchanged` for `rowsUnchanged`, `delta` for `rowsDelta`,
`full-no-base` for conditional replies when the request omits `ifRowsRevision`
or supplies an empty opt-in token, or `full-with-base` when it supplies a revision.
`full-with-base` includes
stale or evicted bases and the rare case where every row changed.
Non-sidebar row modes without the opt-in use `not-sidebar`. Diagnostics derives these labels from
the request and existing response fields without changing the protocol payload.

`openclaw_sessions_list_baseline_retirements_total{cause}` counts retirement
events, not rows or the number of views cleared. Causes are `projection-revision`,
`config`, `identity`, `selection-reset`, `view-evicted` (the 512-slot or 32 MiB
estimated-retention limit), and
`history-evicted` (the 32-generation limit). Only clears or evictions retaining
conditional rows or history count, including empty row lists. Selection-only
and non-conditional views do not count. When a read observes multiple invalidations,
`config` takes precedence
over `identity`, then `projection-revision`; an earlier selection reset already
clears the cache and is counted separately at that point.

`openclaw_sessions_list_base_misses_total{reason}` counts successful full conditional
replies with a nonempty `ifRowsRevision`. `unknown-base` means no eligible history
base was found, including after restart, eviction, or a non-delta revision token.
`all-rows-changed` means the base was found but the delta was not smaller than the
full row list (also possible for an empty list). The existing `full-with-base`
byte attribution stays unchanged. These reasons follow shared serialized replies
out-of-band; no response fields, revision tokens, or identifiers are exported.
Both counters use the bounded asynchronous diagnostics path and exporter cap.
Compare unknown-base misses with retirement events and process identity changes
to distinguish cache churn from first reads after restart; misses alone cannot
prove a restart. OpenTelemetry exports the same observations as
`openclaw.sessions.list.baseline_retirements` and `openclaw.sessions.list.base_misses`,
with the same `cause` and `reason` labels.

`openclaw_chat_history_requests_total` counts successful `chat.history` replies;
`openclaw_chat_history_response_bytes_total` sums their encoded response bytes.
Both use `client_kind` and `source` as above. `shape` uses the first matching
selector: `receipt` for `inputRunIds`, `pending` for `pendingBefore`, `older` for
a positive `offset`, `cursor` for `cursor`, `anchor` for `messageId`, otherwise
`tail`. `limit_bucket` is
`<=20`, `<=80`, `<=200`, or `>200`, with an omitted limit using the handler's
default of 200. `outcome` is the response `kind` (`delta` or `reset`), or `page`
for a normal history page. These counters exclude rejected, failed, and unsent
responses; `chat.startup` remains separate. The byte counters reuse the exact
UTF-8 JSON frame size from `openclaw_gateway_rpc_response_bytes`, before transport
framing or compression, without another serialization or per-row work. No cursor,
offset, identifier, text, or raw limit values become labels; each observed
combination uses one sample in the shared cap.

`openclaw_cron_list_requests_total` uses `source`, `scope`, `compact`, and `page`,
with at most 24 label combinations. `source` has the same meaning as for model
catalog reads. `scope` records parameter presence: `session` when `sessionKey` is
supplied, then `agent` for `agentId`, otherwise `global`. `compact` records whether
the parameter is exactly `true`; `page` is `append` for a positive numeric offset
and `first` otherwise. Counts include later-rejected requests; scope does not
describe the authorized result. No session, agent, query, or offset values are
exported. The former `client_kind` label is omitted; use
`openclaw_gateway_rpc_client_requests_total{method="cron.list"}` for client
attribution. Each observed combination uses one sample in the existing budget.

Queue metrics use a closed `lane` vocabulary: `main`, `system-agent`,
`system-agent-inference`, `cron`, `cron-nested`, `hook-dispatch`, `background`,
`restart-recovery`, `subagent`, `active-memory`, `nested`, `session`, `cli`,
`context-engine-turn-maintenance`, `dreaming-narrative`, `voice`, `talk`,
`workboard`, `facetime`, and `unknown`. Scoped suffixes are omitted and custom
prefixes become `unknown`; full lane identities remain in diagnostic events.
`openclaw_queue_lane_size` reports the last observed individual lane depth within
a class, not the sum of all lanes. `openclaw_queue_lane_wait_seconds` combines all
wait observations in that class. Existing metric names and budgets are unchanged.

Outcome totals aggregate by phase and outcome without a
method dimension. Each method with all four timings, both byte histograms, and the exclusive-sample counter occupies eight aggregate
samples in the shared 16,576-sample cap. An RPC duration histogram occupies one sample
but expands into 44 scrape series (41 finite buckets, `+Inf`, sum, and count).
The four timing histograms therefore use 176 scrape series per method, compared
with 76 previously. Including request and exclusive-sample counters and both
byte histograms gives 236 series per fully observed method (23,600 for 100
methods), plus shared outcome totals. The response-size
and signed heap-delta histograms expand into 20 and 38 series respectively; see
[RPC response size and heap changes](/gateway/diagnostics#rpc-response-size-and-heap-changes). Existing samples keep
updating when a budget fills; unseen label sets for that family are refused
and increment both `openclaw_prometheus_series_dropped_total` and
`openclaw_prometheus_family_series_dropped_total{family="..."}`. Unused family
capacity remains available to other metrics. Check the affected family's drop counter when
interpreting totals or latency percentiles. Async diagnostic queue saturation can
also drop observations, reported by `openclaw_diagnostic_async_queue_dropped_total`.

四个 RPC 时序直方图使用这些有限上限（以秒为单位）：

```text
0.005, 0.01, 0.0125, 0.015, 0.02, 0.025, 0.03, 0.04, 0.05, 0.06, 0.08,
0.1, 0.125, 0.15, 0.2, 0.25, 0.3, 0.4, 0.5, 0.6, 0.8,
1, 1.25, 1.5, 2, 2.5, 3, 4, 5, 6, 8,
10, 12.5, 15, 20, 25, 30, 60, 120, 300, 600
```

在 10 ms 和 30 s 之间，相邻边界最多相差 4/3。分位数仍然在桶内插值；它们是估计值，而不是精确的观察值。例如，先前布局中的 995 ms p99 可以代表 500-1,000 ms 范围内的任何位置的样本。新布局将该间隔分为 600 毫秒和 800 毫秒。其他持续时间直方图保留其现有布局。导出器使用经典的 Prometheus 文本直方图，而不是本机直方图。

所有先前的边界仍然可用于阈值警报。在升级期间，将 `histogram_quantile` 的不同存储桶布局的目标分开，或在聚合之前过滤到旧的常见 `le` 值。每个目标升级后等待完整的查询率窗口，然后再使用新边界比较分位数；不要在记录规则中混合新旧布局。

### <a id="http-cancellations"></a> HTTP 取消

`openclaw_gateway_http_cancelled_total` 统计在完成之前取消的 HTTP 请求，其中 `source="client"` 表示断开连接的客户端，`source="shutdown"` 表示网关关闭。这些预期的取消不会产生未处理的请求错误日志。该指标不包含请求 URL、文件路径或客户端标识符，并遵循现有的诊断启用和异步队列限制。正常的 HTTP 取消不会保留在稳定性事件缓冲区中。

### <a id="worktree-preparation"></a> 工作树准备

`openclaw_worktree_preparation_seconds` 记录每次托管结帐或沙箱准备，包括失败。 `kind` 将 `managed` 创建与 `sandbox` 投影和后端准备情况区分开来。 `template` 区分 `warm`、`cold`、`unavailable` 和 `reused` 现有投影； `outcome` 是 `returned` 或 `threw`。 `phase=total` 是完整的经过时间。其他固定相有 `allocate`、`checkout`、`setup`、`templatePrepare`、`templateApply`、`snapshot`、`synchronizeCanonical`、`synchronizeProjection`、`workspaceLayout` 和`containerStart`。仅记录输入的阶段。嵌套阶段是包容性的，不能求和。路径、会话标识符或模板键都不会成为指标标签。

### Control UI documents

`openclaw_control_ui_document_duration_seconds` measures the Control UI HTML handler.
Its only label is `stage`: `auth_grants`, `identity_avatar`, `plugin_catalog`,
`git_branch`, `preferences`, `render`, or `total`. Preparation stages include awaited
work and run in parallel, so their durations must not be added together. `render`
includes HTML rewriting, CSP preparation, compression, and response submission;
`total` starts at handler entry and includes asset resolution. Neither includes
time queued before the handler or delivery to the browser. Only entered stages
are observed, including on failure; HEAD requests record `render` and `total`.
The JSON bootstrap endpoint and static assets do not contribute samples.
Queued diagnostic traces retain each stage's original start and end times.

### Session diff stages

`openclaw_diff_stage_seconds` records local `sessions.diff` and `checkout.diff`
reads below the one-second slow-log threshold. Labels are limited to `method`
(those two names), `outcome` (`cache-hit` or `cache-miss`), and six fixed stages:

| Stage              | Observation                                                                 |
| ------------------ | --------------------------------------------------------------------------- |
| `admission`        | RPC receipt through handler admission and retained session-read preparation |
| `checkout-resolve` | Session, repository and managed base resolution before the local diff read  |
| `cache-validate`   | Revision validation, including waiting for a shared revision check          |
| `worker-queue`     | Worker admission wait for revision validation and any new diff collection   |
| `git-wall`         | Summed elapsed Git subprocess time during those worker operations           |
| `encode`           | Synchronous response preparation, encoding and transport handoff            |

`checkout.diff` records the cache and worker stages; `sessions.diff` adds request
admission, checkout resolution and response delivery. Durations are seconds.
Cache validation includes its worker queue and Git time, and concurrent Git
commands can overlap: do not add the stage values to estimate request latency.
A settled cached result is a hit; callers joining pending diff collection are
misses. Shared work contributes to each waiting caller, while later cache hits
never replay the cached result's old Git timings. No Git subprocesses means zero
Git wall time, even when filesystem revision validation is expensive.

`openclaw_diff_cache_misses_total` explains misses with a fixed `reason` label:
`cold`, `evicted`, `pending`, `no-revision`, `oversized`, or
`revision-changed-head`, `revision-changed-index`, `revision-changed-untracked-set`,
`revision-changed-worktree-mtime`, and `revision-changed-metadata`. When several
components change, the first in that order is reported. `pending` means the
caller joined an existing load. Only the most recent cache-capacity count of
evictions is remembered; older evicted keys report `cold`. Different request
shapes have separate entries, so there is no key-mismatch reason.

Unavailable revisions use bounded `no-revision-*` reasons where known:

| Suffix                        | Cause                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| `environment`                 | Git discovery overrides, a custom runner, or changed worker environment                 |
| `platform`                    | Native filesystem revision reads are unavailable on this platform                       |
| `metadata`                    | The checkout or its Git directory pointers could not be resolved                        |
| `git-installation`            | Git's system config/attributes paths could not be discovered                            |
| `config`                      | Indirect, oversized, or nonregular config; includes, filters, or external path settings |
| `reftable`, `alternates`      | Ref or object storage needs fresh Git discovery                                         |
| `symlink`                     | Git metadata is indirect                                                                |
| `submodule`, `unmerged`       | Submodule status or unmerged status prevents reuse                                      |
| `status`                      | Git status failed or its output could not be represented exactly                        |
| `permission`, `missing`, `io` | Filesystem access failed, a path disappeared, or another read failed                    |

`oversized` retains its existing label for the 10,000-observation metadata budget
or 1 MiB status-output limit. The optional filesystem inventory includes ignored
files; exceeding it skips that shortcut, while full diffs can still reuse a
bounded changed-file revision. Shared Git refs and metadata have the same
observation budget. Oversized summaries retain their ten-second fallback cache
without repeating revision probes during that window.

`no-revision-missing` means a revision read encountered `ENOENT` or `ENOTDIR`,
not necessarily that the checkout itself is gone. Only a diff result reporting
`not_git` receives a one-second retry window, scoped to the request and Git
environment. Other unavailable results, such as an unknown commit, remain
immediately retryable.
No paths, config values, or error text become metric labels.

Diff revisions use Git's changed-file inventory and relevant file metadata.
Sessions launched from subdirectories or symlink aliases validate the physical
checkout root, just as diff collection does. A held `index.lock` does not disable
revision reads: Git status runs without optional index writes.
Ignored build output and index stat refreshes do not invalidate a result.
Unchanged large checkouts still run one read-only Git status check per shared
validation, but reuse diff collection. Unsupported layouts and inventories that
exceed the bounded revision budget keep fresh diff reads.
Small idle checkouts reuse the semantic revision while their complete filesystem
fingerprint is unchanged, avoiding a Git subprocess on each poll. This worker-local
memo is bounded to 64 entries and retains the existing 10,000-observation metadata
budget; any filesystem change requires Git validation again.

Only completed local cache reads have these outcomes. Remote repository reads,
unknown sessions and failures before cache selection retain the normal RPC
metrics. No paths, checkout IDs, session IDs or request data become labels.
These observations use the existing bounded diagnostic queue when diagnostics
and an interested trusted consumer are enabled. Compare each stage's count;
this metric is attribution for waiting callers, not total host work.

### Chat startup stages

`openclaw_gateway_rpc_stage_seconds{method="chat.startup",phase}` attributes
completed startup work with fixed labels:

| 阶段                | 观察                                                                          |
| -------------------- | ---------------------------------------------------------------------- |
| `session_entry`      | Exact session row preparation and initial access check                 |
| `pending_inputs`     | Pending-input page and orphaned-input reconciliation                   |
| `history_page`       | Transcript page read and display projection                            |
| `startup_projection` | Command preparation and optional settled model projections             |
| `projection_final`   | Final session row readiness, access revalidation and response assembly |
| `session_info`       | Synchronous session snapshot presentation                              |

Only entered phases contribute samples, including when they fail. These are
elapsed durations, including worker queues and scheduling; they do not report
CPU time. Phases can overlap: `session_info` is included in `projection_final`.
Startup projection preparation can overlap the history read. Do not sum
these phases as a request total; use the RPC handler duration for that total.
Labels contain no agent, session, account or transcript identifiers.

### <a id="catalog-list-stages"></a> 目录列表阶段

For `sessions.catalog.list`, the stage histograms use six fixed phase labels:

| 阶段                | 观察                                                                          |
| -------------------- | ------------------------------------------------------------------------------------ |
| `projection_initial` | 当请求必须等待时，初始共享投影准备就绪                  |
| `planning`           | 同步创建和冻结领导者的提供商计划快照         |
| `provider`           | 领导者枚举，包括提供者准入、等待的源工作和完成 |
| `coalesced`          | 追随者等待同一调用者和请求的现有枚举         |
| `projection_final`   | 枚举后所需的共享投影准备情况                               |
| `delivery`           | 同步最终投影、可见性过滤和响应回调             |

每个进入的阶段都会贡献一个完整的经过观察，包括该阶段抛出的时间。不存在未访问的阶段。仅元数据请求不会进入这些阶段。提供者和预测持续时间包括等待的工作和日程安排；它们不是 CPU 时间或共享工作的专有所有权。

线程CPU直方图仅记录`planning`和`delivery`。它的间隔永远不会在遥测发射之前跨越等待和完成。它们包括同线程本机工作和垃圾收集，但不包括工作线程 CPU、后台物化和进度发布。它们是选择的CPU间隔，而不是完整的请求CPU总计。如果 CPU 计数器读取失败，则 CPU 观察将被忽略，同时经过的计时和请求结果仍然可用。计算平均值时比较每个指标本身的计数。

These trusted, payload-free observations use the existing bounded diagnostic
queue and exporter endpoint whenever diagnostics and an interested trusted
consumer are active. They have no slow-log threshold and add no request, session,
provider or host labels. The six elapsed and two CPU populations consume at most
eight aggregate samples, or 152 exposed histogram series, under the existing
16,576-sample cap. Startup-phase emission and its whole-process CPU semantics are
unchanged.

禁用跟踪的 OpenTelemetry 导出器不会请求相位事件。配置的 Prometheus 导出器将这些观察结果记录为指标，而不需要 OpenTelemetry 跟踪。

### <a id="current-sessions-and-work"></a> 当前会话和工作

使用 `openclaw_sessions_active` 作为当前会话负载。它的两个系列使用与 `sessions.list` 和 `activeOnly: true` 相同的实时运行投影来计算正在运行和排队的会话。计数涵盖分页之前的完整操作员名册，包括全局和未知会话；存档会话和 cron 运行历史记录使用列表的默认排除项。与使用 `includeGlobal: true` 和 `includeUnknown: true` 的未过滤操作员列表进行比较，该列表不是仅限于一个代理或查看者的列表。

`openclaw_gateway_active_work` 公开了网关现有活动工作快照中的三个计数：

| `kind`        | 含义                                                                                |
| ------------- | -------------------------------------------------------------------------------------- |
| `agentRuns`   | 承认的代理运行上下文，包括会话名册中不可见的工作。 |
| `chatRuns`    | 尚未中止或请求注册清理的已注册聊天运行。     |
| `queuedTurns` | 尚未中止的排队聊天回合。                                          |

这些类别重叠。不要将它们相加来获得总运行或会话计数。它们涵盖了训练和跑步活动，而不是完整的暂停阻滞剂清单；单独为零并不能确定网关可以挂起。当导出器处于活动状态时，两个仪表都会刷新所有者更改，而无需轮询或读取记录。当相关工作耗尽时，它们就会归零。在网关投影准备好之前以及停止之后，该系列不存在，而不是报告假定的空闲状态。

`openclaw_session_state_total` 是自导出程序启动 **以来状态观察的** 累积计数器，而不是当前会话计数或唯一会话计数。反复观察`processing`不断增加；完成不会减少它。例如，`processing=60` 可以与零实时会话共存。使用`rate(openclaw_session_state_total[5m])`测量观测频率。 `openclaw_session_queue_depth` 同样只是每个诊断状态最新观察到的单个会话队列深度，而不是总排队工作。

```promql
sum(openclaw_sessions_active)
openclaw_gateway_active_work{kind="queuedTurns"}
```

### <a id="runtime-identity"></a> 运行时标识

`openclaw_gateway_build_info` 具有值 `1` 并标识服务于抓取的进程。其`process_instance_id`与`system.info`返回的相同进程拥有的UUID；当进程重新启动时，包括重新使用 PID 时，它会发生变化。 `build_id` 与 `hello.server.buildId` 报告的加载版本匹配，并且当来源不可用时被忽略。更新磁盘上的文件不会更改正在运行的进程的标识。

启用诊断后，导出器会在服务启动时捕获这些事实，然后再记录事件。该指标在现有上限下使用一个聚合样本。没有可选的运行时身份功能的旧主机会忽略它。 UUID 仅限于此信息指标；它不会添加到 RPC 或其他度量标签中。

使用同一抓取中的信息样本来归因新的测量值并在过程更改时分割计数器间隔。它不是健康信号、请求 ID 或导出器纪元：在同一进程中重新启动导出器会重置其计数器，同时保留进程标识。它无法重新标记较旧的样本或建立完整的诊断丢失覆盖范围。

### <a id="event-loop-observation-windows"></a> 事件循环观察窗

`openclaw_liveness_cpu_core_ratio` 测量核心等效项（包括工作线程和本机线程）中的整个进程 CPU 使用情况，并且可能超过 `1`。将其与主线程延迟和利用率一起解释；请参见 [CPU 压力和事件循环延迟](/gateway/health#cpu-pressure-and-event-loop-delay)。

事件循环直方图记录每个已完成的网关运行状况监控窗口的最大延迟。计数器对这些窗口所代表的秒数进行求和。两者都是累积的：较晚的健康窗口不会消除较早的高延迟观察。准备情况、状态和抓取请求会消耗已完成的观察结果，而无需提前或重置采样窗口。

监视器每 20 毫秒对经过的事件循环间隔进行采样，并在至少一秒后完成一个窗口，或者更快地发出延迟警告。它保留了普通窗口重置之间的待处理间隔，因此在逾期样本之前读取运行状况无法消除该延迟。直方图计数是窗口计数，而不是停顿计数。直方图分位数描述窗口最大值，而不是采样的事件循环延迟分布或其整体 p99。这些指标没有请求标签或跟踪归因，并且无法识别被阻止的 JavaScript 函数。

Collection 使用上面的插件支持。它在感兴趣的指标导出器运行时启动；它不会回填较早的窗口。有意的监视器重置会丢弃未完成的窗口。诊断队列丢弃、导出器的系列上限和进程重新启动也可能会丢失观察结果。评估覆盖范围时，请注意现有的丢弃计数器和代表持续时间计数器。准备决策和持续的活性警告阈值保持不变。

### Main-thread stall attribution

`openclaw_gateway_main_thread_stall_seconds{task}` records individual main-thread
tasks lasting at least 250 milliseconds. Its `_count` counts recorded tasks;
`_sum` totals their elapsed seconds. Buckets are 0.25, 0.5, 1, 2.5, 5, and 10
seconds, plus `+Inf`. The `task` label comes from code-owned work scopes and passes
through the exporter's normal label sanitizer and series cap. It contains no
request IDs or message content.

`openclaw_gateway_main_thread_stalls_dropped_total` counts records omitted when
the attribution buffer fills. It appears only after the first loss; the histogram
appears only after the first recorded stall. Diagnostic queue drops and exporter
restarts can also lose observations, so an absent histogram does not establish
that no stalls occurred. Unlike event-loop window maxima, these observations
attribute elapsed execution to a work scope; they do not provide CPU profiles.

### <a id="worker-request-queues"></a> Worker 请求队列

`openclaw_worker_queue_depth{kind}` reports requests awaiting dispatch across
worker owners of that kind. It includes SQLite writer capacity waiters and scoped
read-only requests, and excludes requests that already hold an execution slot.
`openclaw_worker_queue_wait_seconds{kind,request_class}` measures enqueue to
dispatch and retains the duration histogram buckets for queue-wait quantiles.
`openclaw_worker_request_seconds{kind,request_class}` measures dispatch
to reply or failure using cumulative `_sum`, `_count`, and the `+Inf` bucket. Cancellation
before dispatch removes the queued request without adding a duration sample.

`openclaw_worker_request_phase_seconds{kind,request_class,phase}` breaks completed
SQLite writer requests into observed intervals, retaining `_sum`, `_count`, and
the `+Inf` bucket for each phase:

| 阶段      | 间隔                                                                 |
| ---------- | ------------------------------------------------------------------------ |
| `dispatch` | 通过主机准备时隙分配到第一个`postMessage`。     |
| `delivery` | 首先`postMessage`给工人收据，包括冷工人启动。    |
| `input`    | 工作人员收到完成命令重建的信息，包括所有帧。 |
| `prepare`  | 命令重构到后端执行。                             |
| `execute`  | 后端执行，包括所有者代码、准入交换和SQL。   |
| `result`   | 执行通过清理、序列化和结果框架结束。        |
| `reply`    | 最终答复准备并通过经纪人收据发布。              |

The request and phase families no longer export finite buckets. Removed series
are `openclaw_worker_request_seconds_bucket` and
`openclaw_worker_request_phase_seconds_bucket` with `le` equal to `0.005`, `0.01`,
`0.025`, `0.05`, `0.1`, `0.25`, `0.5`, `1`, `2.5`, `5`, `10`, `30`, `60`, `120`,
`300`, or `600`, for every label set. No families or labels are renamed. Existing
wall-time totals, request rates, and mean-duration queries remain unchanged;
request and phase quantiles are no longer available. Queue-wait quantiles, RPC
histograms, GC attribution, and payload request-class counters are unchanged.

Prometheus 订阅启用这些时间戳，无需重新启动或诊断标志。大结果传输保留在`result`；输入和结果帧为完整请求的每个阶段生成一个样本。缺失或无效的间隔不会产生任何样本。打开、关闭和失败的请求可能会忽略它们从未到达的阶段。 `postMessage` 完成与工作人员活动重叠，不会添加为另一个阶段。代理收到后的呼叫者调度不属于这些阶段。

任务类型使用其注册的运行时入口点名称，例如 `gitOperations`、`preparedModelCatalog`、`codeModeNode` 和 `sessionTranscript`。独立捆绑工作线程具有固定名称，例如 `diskBudget`、`memorySearch` 和 `teamReports`。无法识别的 SDK 工作文件名使用 `extension`；任意文件名和路径永远不会成为标签。这取代了广泛的 `compute` 和 `other` 任务存储桶，并重命名了以前分组的任务类型，因此更新选择这些旧标签的查询。

SQLite transport kinds remain `sqlite_read` and `sqlite_writer`. Request classes
retain `open`, `close`, `transcript_read`, `sessions`, `transcripts`,
`domain_execute`, `plugin_state`, `auth_profiles`, and `cron`. Other commands use a
fixed operation family, such as `workerInference`, `capture`, or `diagnostic`.
Audit writer, database lifecycle, and state lease commands have finer labels such
as `audit.writer.process`, `database.walMaintenance`, and `stateLease.renew`.
Unknown commands retain `execute`; unknown request classes become `other`.
The allowlists bound cardinality without publishing session IDs, database paths,
command suffixes, or caller-provided names. The exporter's shared series cap still
applies.

`transcripts` 请求系列包括存储的事件追加和保留。

Known session writer commands outside the transcript and history families retain
their exact owner names, including `session.entries.replace`,
`session.lifecycle.deletePlan`, `session.lifecycle.delete`,
`session.archivePruning.pruneRetention`, `session.archivePruning.reclaimPages`, and
`session.metadata.append`. Unknown `session.*` commands still use `sessions`, so
queries that compare with older builds should aggregate `sessions` with the
`session.*` labels. Cron, plugin-state, transcript and history commands keep their
family labels. The closed vocabulary lives in `src/infra/sqlite-worker-request-class.ts`
and also applies to worker payload-byte metrics. The `execute` phase includes I/O and
commit waits, not just SQL or CPU.

共享状态读取使用类型 `stateRead`（以前称为 `state_read`）以及与 SQLite 编写器相同的有界操作系列分类器。示例包括 `devicePairing`、`acpSessions`、`workers` 和 `cron`；独立准入读取使用 `admit`。读取所有者在队列准入之前提供操作，因此队列等待和执行使用相同的类，而不标记请求有效负载。

Dispatch 是主机调度程序分配的插槽，而不是工作端 CPU 时间戳。请求持续时间包括准备、冷工启动、运输、主机交换和 I/O. 一般任务池报告 `task`； SQLite 命令保留其有界操作系列。这些指标不会分隔同一工作线程入口点的各个池，并且无范围的一次性检查子流程位于队列计量器之外。身份和头像池与其他计算池共享计算准入；他们的队列等待本身并不能证明他们自己的工人限制太小。

观察使用现有的异步诊断队列，并在消费者订阅时开始。队列丢弃可能会丢失样本或将仪表保留为上次交付的值，直到另一个请求更新它。在解释饱和区间之前检查 `openclaw_diagnostic_async_queue_dropped_total`。工作人员限制、调度顺序或取消行为没有变化。

```promql
# Worker wait p99, by kind and bounded request family
histogram_quantile(0.99,
  sum by (le, kind, request_class) (rate(openclaw_worker_queue_wait_seconds_bucket[5m])))

# Request classes occupying dispatch slots for the most wall time
sum by (kind, request_class) (rate(openclaw_worker_request_seconds_sum[5m]))

# Where SQLite writer requests spend their observed wall time
sum by (request_class, phase) (rate(openclaw_worker_request_phase_seconds_sum[5m]))

# Shared-state read rate, by operation family
sum by (request_class) (rate(openclaw_worker_request_seconds_count{kind="stateRead"}[5m]))
```

### <a id="memory-and-process-churn"></a> 内存和进程搅动

#### Heap headroom and a sustained-pressure alert

On Node, the following gauges use `thread="main"` or the existing bounded
worker script names (including `other`). They never label by thread ID, session,
or path:

| Metric                                        | Meaning                                                                                                                          |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `openclaw_heap_size_limit_bytes`              | V8 heap limit; smallest limit among fresh workers of a script                                                                    |
| `openclaw_heap_used_ratio`                    | Current used heap divided by that isolate's limit; largest ratio among fresh workers of a script                                 |
| `openclaw_heap_old_generation_after_gc_bytes` | `old_space` plus `large_object_space` at the last observed major-GC epilogue; largest byte count among fresh workers of a script |
| `openclaw_heap_old_generation_after_gc_ratio` | That post-GC byte count divided by the isolate's limit; largest individual ratio among fresh workers of a script                 |

The existing native GC profiler records the post-GC baseline at collection time,
then drains on its existing one-second cadence. Allocations between collection
and the next memory heartbeat do not change that baseline. Minor collections do
not replace it. No additional timer, forced collection, heap snapshot, or
per-collection JavaScript callback is installed. Baselines are absent until a
major collection is observed, and reset when the isolate's last GC observer
stops. Native-only worker fallback samples cannot report post-GC baselines.
Bun omits these V8-specific gauges.

Use the exported ratios directly: dividing grouped byte gauges by grouped
limits can combine different workers. A script's ratio describes its most
pressured sampled isolate, not an average or a permanently identified worker.
Workers without a fresh sample are excluded; use the coverage counts below to
detect missing observations.

For Prometheus alerting (or an equivalent Grafana alert with a 10-minute pending
period), start with:

```yaml
groups:
  - name: openclaw-heap
    rules:
      - alert: OpenClawSustainedHeapPressure
        expr: openclaw_heap_old_generation_after_gc_ratio > 0.70
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "OpenClaw retained heap exceeds 70% of its V8 limit"
          description: "Inspect heap headroom, worker coverage, GC duration, and external memory before reducing the heap limit."
```

The last observed post-GC baseline persists between major collections; this rule
does not require another collection during the pending period. For worker groups,
different isolates can supply the maximum over that period. External memory and
ArrayBuffers are separate from the V8 heap limit. Their existing main/worker
metrics remain necessary, and ArrayBuffers are already included in external
memory.

Node does not expose a supported JavaScript count-only near-heap-limit callback.
Consequently these metrics do not include a native near-limit callback count.
The snapshot/profile near-limit APIs write diagnostic artifacts and are not
enabled by this exporter. Existing sampled memory-pressure warnings remain
available, but are not native near-limit notifications and cannot guarantee
warning before a rapid fatal allocation. Adding the rule to your Prometheus or
Grafana installation is a separate operator action.

#### Memory samples and worker coverage

`openclaw_memory_bytes` 公开 `rss`、`heap_total`、`heap_used`、`external`、`array_buffers`、`worker_heap_total` 和 `worker_heap_used`。 RSS涵盖了整个过程。无前缀堆和本机缓冲区值覆盖了主要隔离区； `array_buffers` 包含在 `external` 中，因此请勿将它们添加在一起。这些值并不考虑每个本机分配或分配器领域。

Worker totals sum completed native heap samples from live Workers created after
the resource registry starts. On Node, this includes direct plugin Workers;
nested Workers, native-library thread pools (such as Discord DAVE's Rayon pool),
and V8's internal threads are outside the parent registry.
The 30-second diagnostics heartbeat starts a nonblocking refresh, retaining at
most one outstanding request per Worker. Samples expire after 60 seconds and
are removed when the Worker exits. Compare `openclaw_worker_heap_sampled_count`
with `openclaw_worker_count`: startup, unavailable APIs, and stalled Workers can
produce partial totals. No heap snapshot or extra sampling timer is created.
Both count metrics also expose `script="..."` series: `openclaw_worker_count`
counts all live Workers for that script, including those awaiting or missing a
fresh sample, while `openclaw_worker_heap_sampled_count` counts its fresh samples.
The original unlabeled series retain the aggregate totals. Select
`{script!=""}` when summing script series to avoid counting the aggregate again.
`openclaw_worker_heap_used_bytes{script="..."}` sums fresh heap samples for each
Worker script. `openclaw_worker_external_bytes` and `openclaw_worker_array_buffers_bytes`
sum the corresponding available counters from those same samples by `script`.
ArrayBuffer bytes are included in external memory; do not add them together.
Native-only heap samples provide external memory but no ArrayBuffer count, so
ArrayBuffer totals can cover fewer Workers than the heap sample count. Missing
counters are omitted, while measured zero bytes are exported as zero.
Dedicated SQLite archive and reclamation workers, including reusable cold-restore
carriers, serve these isolate-local counters through the same diagnostics channel.
On Node, `openclaw_worker_heap_space_used_bytes{script="...",space="..."}` sums
used bytes by V8 heap space for Workers serving the private memory channel. It
shares the existing heartbeat, sample expiration, and exit cleanup. Space names
come from V8's finite native set; labels contain no paths, account details, or
catalog contents. Compare old, large-object, and code spaces to locate worker
heap growth without a snapshot. Native-only fallback samples and Bun omit these
space counters, so their coverage can be smaller than the heap sample count.
`openclaw_heap_space_bytes` remains the main isolate's separate space breakdown.
Labels use a fixed allowlist of runtime-entrypoint, pooled, and bundled plugin Worker basenames, normalized to
`.js` in source and packaged runs; unknown, eval, and unwrapped third-party Workers
use `other`. Full paths and eval source are never recorded. A script's series
disappears when it has no live, fresh samples; its count series disappear when
it has no live Workers. Memory-pressure logs include the
same byte counts and Worker coverage counts, plus `workerHeaps`: the five largest
individual fresh Worker heaps as `{script, heapUsed, heapTotal}` (bytes), using the same
bounded script names.

会话记录数据库通道在五分钟空闲后退出，释放其隔离堆以及保留的读取器。请求重置车道的空闲期限；主动读取和主机回调在停用之前完成。下一个请求通过正常的数据库准入重新创建通道的工作人员。单独的 SQLite 手柄保留窗口仍为 30 分钟。

`openclaw_worker_started_total{script="..."}` 和 `openclaw_worker_retired_total{script="...",reason="..."}` 通过相同的心跳公开累积启动和确认的本机退出。退休原因为 `idle_timeout`、`memory_pressure`、`closed`、`rotation`、`cancelled`、`failure`、`eviction`、`idle-expiry`、`dispose`、 `shutdown`、`crash`、`gc-thrash` 或 `exit`（当所有者未指定原因时）。代码模式区分热缓存驱逐、空闲到期、显式处置、主机关闭、本机崩溃和 GC-watchdog 退休；请参阅 [ 代码模式执行器 ](/tools/code-mode/executors)。在 Worker 退出之前，退休请求不算数；失败的终止和重试不会重复计算。计数器在导出器重新启动后仍然存在，并随进程重置。使用 `60 * rate(openclaw_worker_started_total[5m])` 表示脚本每分钟的启动次数。这些计数共享上述注册表覆盖范围限制；它们不测量退出释放的常驻内存。

`openclaw gateway call diagnostics.lanes --json` also reports `workerCount`,
`postgresBridgeCount`, `workerPoolCount`, and `workerPools`. The bridge count also
includes bridges inside registered worker parents; direct bridges overlap
`workerCount`, so the two counts must not be added. Each pool entry contains a process-local
`poolId`, an allowlisted `script`, and its live `workerCount`. The response lists
the 100 largest live pools; `workerPoolCount` includes all live pools. Counts
include pending retirements until native exit and disappear when a pool has no
live Workers. Direct Workers contribute to `workerCount` without a pool entry.
These are JavaScript Worker counts, not an operating-system thread census.

`openclaw_child_process_spawn_total{family="...",operation="..."}` 通过 OpenClaw 的共享生成和执行所有者来计算成功启动，包括代理和本机 PTY 启动以及流式工作区库存运行程序。 Windows PTY 在异步 PID 发布后首次输出或退出时归属。必须启用诊断。现有的心跳至少在一分钟后发布累积计数，调试日志使用实际经过的时间间隔报告计数和速率。失败的启动、绕过这些所有者的直接调用以及由子项启动的后代都被排除在外。系列是固定的可执行文件名称白名单；无法识别的命令变为 `other`。 Git 发布带有有限的 owner/operation 标签：`repository.identities`、`repository.branches`、`checkout.revision`、`checkout.context`、`checkout.diff`、`checkout.baseline`、`pull-request.branch-facts`、`worktree.snapshot`、 `worktree.cleanup`、`worktree.provision`、`worktree.inspect`、`worktree.recovery`、`workspace.inventory`、`workspace.manifest`、`project.clone`、`workspace.result-cleanup`、`session.materialize` 或`publication`。直接主机运行者还可以识别 `github.identity`、`project.checkout`、`update.inspect`、`worktree.config`、`worktree.maintenance`、`workspace.sync` 和 `workspace.result`。当父级启动 Git 时，工作人员操作保留其承认的所有者，包括并行批处理和重试。流式工作空间清单和打包命令默认为 `workspace.inventory`，同时保留承认的周围所有者。 Git 在没有承认的所有者的情况下启动，使用固定的 `unscoped.<command>` 标签，例如 `unscoped.config`、`unscoped.rev-parse` 或 `unscoped.status`。在对命令进行分类之前，会跳过全局 Git 选项及其值；无法识别的命令、别名和选项布局使用 `unscoped.other`。这些标签将替换 `unknown` 以进行无范围启动，因此请更新选择该标签的查询。无效的显式所有者仍使用 `unknown`。其他可执行系列使用有界所有者，例如 `agent.exec`、`shell.snapshot` 和 `service.relay`，或固定后备分类，例如 `unscoped.shell-command`、`unscoped.shell`、`unscoped.runtime`、`unscoped.version`、`unscoped.gh` 和`unscoped.command`。代理执行人员的继电器保留 `agent.exec`。 SQLite 读取发布保留其 `sqlite.scoped-read.broker`、`sqlite.scoped-read.native`、`sqlite.session.broker` 或 `sqlite.session.native` 标签。更新查询，选择 `operation="none"` 以选择相关所有者或删除操作过滤器以保留每个系列的视图。 Linux OOM-protection exec 包装器报告逻辑目标系列，因为代理可以省略 shell。参数、存储库路径、会话 ID 和自由文本调用者名称永远不会被记录。对于按 Git 所有者分组的每分钟启动次数，请使用 `60 * sum by (operation) (rate(openclaw_child_process_spawn_total{family="git"}[5m]))`。要保留以前的每个系列视图，请使用 `60 * sum by (family) (rate(openclaw_child_process_spawn_total[5m]))`；该窗口容纳分钟批量的出版物。记账路径都不会改变压力阈值或用户工具执行。

`workspace.result-cleanup` 标识启动后工作人员安置的孤立参考库存。它每次完整恢复扫描最多连续检查八个签出根，并产生活动网关请求。现有的恢复调度程序继续未完成的工作；仅针对该启动清理过程保留记录已完成的根。正常结果结算仍然会立即删除自己的裁判。

### Pool worker task and GC totals

Shared compute workers can finish and retire between scrapes. Their task and GC
counters accumulate in the existing worker registry across retirement and pool
recreation. The diagnostics heartbeat republishes these absolute totals without
double-counting. They reset with the Gateway process; an exporter restart recovers
the registry's totals on the next heartbeat.

Labels contain a bounded `worker_class` (`reader`, `file-reader`, `compute`,
`writer`, `singleton`, or `other`) and the allowlisted `script` basename described
above. GC counters also carry the same `kind` values as
`openclaw_gc_duration_seconds`. No worker, pool, session, or task ID is exported.

SQLite broker workers share these totals under
`worker_class="writer",script="sqlite-store.worker.js"`, across all databases and
worker retirements. They omit `openclaw_worker_tasks_completed_total` because
broker operations do not use the pool task-reply protocol. This adds at most four
series to each existing GC counter family (one per kind) and one heap high-water
series, independent of database or worker count.

`openclaw_worker_tasks_completed_total` counts observed terminal pool task replies,
including handled failures. `openclaw_worker_gc_duration_seconds_total` and
`openclaw_worker_gc_collections_total` record elapsed GC seconds and collection
counts. `openclaw_worker_gc_reclaimed_bytes_total` sums positive differences
between heap usage before and after each observed collection. Reclaimed bytes are
an allocation-pressure proxy, not exact allocated bytes: retained allocations,
external memory, and garbage not yet collected are excluded.

`openclaw_worker_heap_used_high_water_bytes` retains the largest observed
individual worker heap usage for each label set. It is a gauge for context, not a
byte counter or a sum of simultaneous worker heaps. It can miss peaks between
samples, and remains visible after the last worker exits.

Workers report through the existing periodic memory channel. The native sampler
drains GC samples once per second; broker samples travel with the next memory
sample. The 30-second diagnostics heartbeat publishes the cumulative totals, so a
15-second scrape window cannot precisely locate a collection. Inspector-triggered
collections contribute to `mark_sweep_compact`; the native profiler does not
expose a forced flag. Task replies carry
only a completion marker, without a heap read or another per-task round trip.
Healthy pool retirement flushes the last GC batch and heap sample over the same channel
before stopping the worker, with a 100 ms best-effort limit. Collection requires
enabled diagnostics and an interested consumer. Tasks before activation are not
backfilled. Forced termination, crashes, cancellation, or a retirement flush timeout
can lose the unfinished interval; periodic reports preserve earlier observations.
Bun does not provide native GC samples, so its GC counters are absent. The existing
GC histogram remains available for duration distributions.

For provider prompt preparation, compare GC seconds and reclaimed bytes per
completed task over the same workload window:

```promql
sum(rate(openclaw_worker_gc_duration_seconds_total{worker_class="compute",script="provider-prompt-state.worker.js"}[5m]))
/
sum(rate(openclaw_worker_tasks_completed_total{worker_class="compute",script="provider-prompt-state.worker.js"}[5m]))
```

```promql
sum(rate(openclaw_worker_gc_reclaimed_bytes_total{worker_class="compute",script="provider-prompt-state.worker.js"}[5m]))
/
sum(rate(openclaw_worker_tasks_completed_total{worker_class="compute",script="provider-prompt-state.worker.js"}[5m]))
```

Use windows with completed tasks; an empty denominator does not establish zero
cost. A task is not necessarily an agent turn, so use a matching turn counter
when the workload can issue multiple tasks per turn. For GC seconds per created
agent turn, align both sides to the same Gateway and workload window:

```promql
sum by (instance) (increase(openclaw_worker_gc_duration_seconds_total{worker_class="compute",script="provider-prompt-state.worker.js"}[30m]))
/
sum by (instance) (increase(openclaw_session_turn_created_total[30m]))
```

Replace the numerator with `openclaw_worker_gc_reclaimed_bytes_total` for reclaimed
bytes per created turn. Keep the same traffic mix and allow in-flight turns and
worker retirement to settle at window boundaries. Compare the retained heap
high-water separately with
`openclaw_worker_heap_used_high_water_bytes{worker_class="compute",script="provider-prompt-state.worker.js"}`;
do not apply `rate()` to that gauge. Before/after windows must both have these
metrics enabled; earlier deployments cannot be backfilled.

### <a id="garbage-collection-duration"></a> 垃圾收集持续时间

`openclaw_gc_duration_seconds` 记录 Node.js 为主要隔离和仪表工作人员报告的已用垃圾收集 （GC） 持续时间。 `kind` 是 `scavenge`（次要）、`mark_sweep_compact`（主要）、`incremental` 或 `weak_processing`，取自本机 GC 配置文件的集合类型。 `thread` 是 `main` 或列入许可名单的工作脚本基本名称；未知的工作脚本使用 `other`。本机采样报告 `reason="other"`：`GCProfiler` 不公开回调标志。 SDK 生产者仍可以提供有界回调标志标签 `none`、`forced`、`synchronous_phantom_processing`、`all_available_garbage`、`all_external_memory`、`schedule_idle` 或 `construct_retained`。这些标志并不是 V8 启动收集的完整内部原因。

代码模式 Node 工作线程还带有一个可重用的 `slot` 标签（从 1 到 64）。工作线程注册表保留一个槽，直到本机工作线程退出（包括待退休），然后使其可供重用。超过 64 的并发工作人员保留脚本级归因，没有槽位；其他工作脚本也保留脚本级别的属性。槽不是线程 ID 或会话标识。计数器会在一个槽位的占用者之间累积，因此费率窗口可以跨越多个工作人员。省略归因的较旧 SDK 生产者使用 `kind="unknown",reason="other",thread="main"`。 SDK- 提供的未知种类和工人名称在事件发射时折叠为 `unknown` 和 `other`。每个观察都是一个 GC 条目，而不是 CPU 时间、分配的字节或保证的世界暂停。将其存储桶计数与事件循环窗口最大值进行比较，以调查 GC 是否是造成停顿的可能因素；匹配的刮擦间隔并不能证明因果关系。

收集使用现有的诊断支持，并在诊断心跳观察到感兴趣的使用者（例如指标导出器）时启动。心跳启动后添加的消费者可能会等到下一个 30 秒的滴答声，或者如果事件循环停止则等待更长的时间。观察者激活之前的条目不会被回填。在交付条目时会检查需求，因此在下一次心跳之前短暂的消费者间隙仍然会产生延迟的观察结果。失去最后一个消费者会抑制新的出口；观察者在下一个心跳时断开连接。禁用诊断或停止心跳会立即断开主观察者的连接，并通过其现有的内存遥测端口发送工作线程断开连接请求。繁忙的工作进程在其事件循环恢复时处理该请求；与此同时，出口受到抑制。

The histogram is absent until the first observation, so absence does not prove
zero GC. At startup, the exporter reserves four slots within the GC family's
384-entry ceiling for native main-thread GC (`reason="other"`), so startup traffic cannot prevent
these histograms from appearing later. Reservation does not add observations.
Queue drops, the series cap for other GC labels, observation gaps and process restarts limit
coverage. Diagnostics disable/re-enable preserves the exporter's existing
counters; restarting the exporter resets them as usual. One shared native profiler
per isolate drains on an unreferenced one-second timer instead of scheduling
JavaScript after each GC. Sampling does not force GC or collect application payloads.
Worker GC batches
reuse the memory telemetry port; port closure stops its observer. Workers without
that port, nested workers outside this registry, and runtimes without native GC
entries are not covered. Worker exit can lose a final undelivered batch.

`openclaw_heap_used_after_major_gc_bytes{thread="main"}` records the full main
isolate's used heap at the native `MarkSweepCompact` epilogue. Its companion
`openclaw_heap_used_after_major_gc_timestamp_seconds` records the Unix time when
the existing observer drains that sample, normally within one second of collection
but later if the event loop is blocked. V8's profiler does not expose a
per-collection timestamp. Scavenges and incremental collections update neither
gauge. No extra collection, polling, heap read, or observer is added.

Both gauges are absent until an observed major collection and retain their last
sample until another major collection or exporter restart. Use the timestamp to
check freshness; a large old-space limit can make major collections rare.
**A minimum of `heap_used` over a time window is not a leak signal under a large
old-space limit:** it can mostly measure garbage awaiting the next major GC.
Compare fresh post-major-GC samples under comparable workloads instead.

Workers reuse the existing GC batches on their memory telemetry channel, with
`thread` set to the same bounded worker-script label as the GC histogram. A
worker-kind gauge is the most recently received isolate sample, not a sum or
maximum across workers of that kind; delayed batches can arrive out of order.
It remains after worker exit, so check its timestamp. Workers without that
channel (including native-only memory fallbacks), unregistered nested workers,
and Bun isolates are omitted. No worker slot or thread ID label is added.

直方图的 `_count` 和 `_sum` 是每个标签集的收集计数和总经过秒数。需要单个总计的现有查询应聚合新标签；选择 `thread="main"` 以保留主隔离范围：

```promql
sum by (kind, thread) (rate(openclaw_gc_duration_seconds_count[5m]))
sum by (kind, thread) (rate(openclaw_gc_duration_seconds_sum[5m]))
```

要找到繁忙的代码模式隔离并将其最新使用的堆与其实际的 V8 限制进行比较：

```promql
60 * sum by (slot, reason) (
  rate(openclaw_gc_duration_seconds_count{thread="code-mode-node.worker.js",kind="mark_sweep_compact",slot!=""}[5m])
)
openclaw_code_mode_worker_heap_bytes{kind="used"}
  / ignoring(kind) openclaw_code_mode_worker_heap_bytes{kind="limit"}
```

`openclaw_code_mode_worker_heap_bytes` 复用现有的内存心跳，并通过 `slot` 和 `kind="used"` 或 `kind="limit"` 标记样本。工作人员退出或过时采样后，仪表在下一个内存采样时消失；在没有 V8 的情况下，运行时会忽略缺少的限制。脚本级工作线程堆指标继续包括所有工作线程，包括槽溢出。没有引入额外的堆中断或采样定时器。

`openclaw_code_mode_worker_memory_bytes` 使用内存心跳已携带的计数器，公开与 `kind="external"` 和 `kind="array_buffers"` 相同的插槽。丢失的计数器被省略，并且在退出或过时采样后，仪表在下一个内存样本上消失，就像堆仪表一样。插槽溢出仍然包含在脚本级总计中。这些计数器并不考虑每个本机分配或分配器区域。

OpenTelemetry 的 `openclaw.gc.duration_ms` 使用相应的 `openclaw.gc.kind`、`openclaw.gc.thread` 和可选的 `openclaw.gc.worker_slot` 属性。

## Plugin metric families

Enabling Prometheus alone exports core metrics, not every plugin's metrics. To add a plugin's counters, gauges, and histograms to the same scrape, set `plugins.entries.<id>.allowMetrics` to `true` for **that plugin**. If omitted or `false`, its `api.metrics` is undefined. Other plugins are unaffected.

```json5
{
  plugins: {
    entries: {
      "diagnostics-prometheus": { enabled: true },
      "my-plugin": { enabled: true, allowMetrics: true },
    },
  },
}
```

This controls plugin-published metrics, not core measurements or a plugin's own HTTP routes. Anyone who can read the shared scrape can read these metrics; don't put secrets or personal identifiers in labels. The opt-in does not enable the plugin or an exporter. An opted-in plugin can register before Prometheus starts. Samples recorded with no listener are discarded, not buffered. Starting or stopping the exporter does not require the producer to restart. Today only `diagnostics-prometheus` exports these families.

Plugin code can use the optional API:

```ts
const metrics = api.metrics?.register({
  families: [
    { name: "retain_total", type: "counter", help: "Retains by outcome", labels: ["outcome"] },
    {
      name: "recall_seconds",
      type: "histogram",
      help: "Recall latency",
      buckets: [0.05, 0.1, 0.5, 1, 5],
    },
  ],
});
metrics?.counter("retain_total").inc({ outcome: "ok" });
metrics?.histogram("recall_seconds").observe({}, 0.12);
```

- The host prefixes every family with `openclaw_plugin_<plugin id>_`; non `[a-z0-9_]` characters in the id become `_`. The example above exports `openclaw_plugin_my_plugin_retain_total` for a plugin with id `my-plugin`. Two plugins cannot register the same exported name, and a histogram also reserves its `_bucket`, `_sum` and `_count` names, so no other family (from the same plugin or another) can use them.
- Names match `[a-z][a-z0-9_]*`, counters end in `_total`, label names are declared up front, and histogram buckets are finite and strictly ascending. `register()` throws on an invalid declaration, so the error shows up when the plugin loads.
- Every sample must carry exactly the declared labels. A sample with other labels is dropped and the plugin logger warns once per family. Label values that fail the low-cardinality policy (`[A-Za-z0-9_.:-]`, up to 120 characters) are exported as `other`.
- A counter `inc(labels, 0)` exports that label set at 0 before its first event, so `rate()`, `increase()` and `absent()` can tell an idle label set from a missing one. On an existing label set it changes nothing. The label set counts against the family limit like any other.
- Plugin families use the shared total capacity, each family keeps at most 128 label sets, and drops appear in `openclaw_prometheus_family_series_dropped_total{family="openclaw_plugin_..."}`. All families compete for actual retained entries; unused per-family capacity is not withheld.
- Samples are recorded only while the exporter runs and reset when it stops, like core metrics. Record from runtime paths (routes, services, hooks): the exporter starts after plugins register.
- Samples are accepted only while the recording plugin instance is the published one. During a reload the replacement instance can register the same families without disturbing the live one, but samples it records before the reload commits (from `register()` or a service start) are dropped, and the live instance keeps recording. If the reload fails and the previous instance is restored, its families and recorders keep working without registering again.
- Calling `register()` again from the same instance replaces that instance's families: a family left out disappears from the next scrape, and recorders from the earlier call stop recording. A family whose type, help, labels or buckets changed across a reload starts over under its new shape once the reload commits: when the previous instance is disposed, or at the first new sample, whichever comes first.
- When a plugin instance is disposed (disabled, uninstalled, or replaced by a committed reload), the families no other instance of that plugin still declares are dropped from the scrape and their names are released. Its retained recorders stop recording, and `register()` on its retained `api.metrics` throws.
- The TypeScript type is `NonNullable<OpenClawPluginApi["metrics"]>`; the SDK exports no separate name for it.

## <a id="label-policy"></a> 标签政策

<AccordionGroup>
  <Accordion id="bounded-low-cardinality-labels" title="有界、低基数标签">
    Prometheus 标签保持有界和低基数。导出器不会发出原始诊断标识符，例如 `runId`、`sessionKey`、`sessionId`、`callId`、`toolCallId`、消息 ID、聊天 ID 或提供商请求 ID。

    标签值会被脱敏，并且必须符合 OpenClaw 的低基数字符策略。不符合该策略的值会根据指标不同被替换为 `unknown`、`other` 或 `none`。看起来像带作用域的 agent session key 的标签也会被替换为 `unknown`。

  </Accordion>
  <Accordion id="series-cap-and-overflow-accounting" title="系列上限和溢出核算">
    The exporter retains at most **16,576 aggregate label sets** across counters, gauges, and histograms. Each histogram consumes one entry, regardless of its bucket count; the rendered scrape has more time series. The WebSocket frame-size family is different: its nine cumulative scalar bounds each consume an entry, so 200 event names use 1,800 entries.

    Capacity is charged only when a label set is retained. Per-family ceilings do not reserve or pre-subtract entries from the total, so a large but mostly unused family cannot starve smaller families. Existing entries continue updating after admission fills. Clearing gauges or retiring plugin families releases their actual entries for reuse.

    The following ceilings apply per family (all names have the `openclaw_` prefix):

    | Ceiling | Families |
    | --- | --- |
    | 2,048 | `gateway_ws_event_frame_bytes` |
    | 1,024 | `worker_request_phase_seconds` |
    | 640 | `worker_heap_space_used_bytes` |
    | 512 | `gateway_rpc_client_requests_total`, `worker_message_payload_bytes_total`, `worker_queue_depth`, `worker_queue_wait_seconds`, `worker_request_seconds` |
    | 384 | `gc_duration_seconds` |
    | 257 | `sqlite_reader_operations_total`, `sqlite_reader_read_bytes_total` (256 operation names plus `other`) |
    | 256 | All other `gateway_rpc_*` families; `gateway_ws_event_bytes_total`, `gateway_ws_event_wire_bytes_total`, `gateway_ws_events_total`, `gateway_ws_session_event_bytes_total`, `gateway_ws_session_event_frames_total`; `heap_space_bytes` |
    | 128 | Every other core or plugin family |

    Metric names and labels are unchanged. The former reserved allocation could exhaust its small overflow pool even while thousands of entries were unused. These ceilings retain the former effective per-family maxima, except that the two SQLite reader families now cover their owner's full bounded domain.

    Per-family ceilings still contain runaway label growth. Worker phases multiply `kind × request_class × phase`: 400 fully timed combinations need 2,800 phase entries, exceeding that family's 1,024-entry ceiling. The hard total cap applies even when every family is below its own ceiling. At total saturation, a new label set can be refused in any family, including a late-arriving one; no family has a guaranteed allocation.

    Rejected new-series observations increment `openclaw_prometheus_series_dropped_total` and `openclaw_prometheus_family_series_dropped_total{family="..."}`. Repeated observations of the same rejected label set increment again; these counters do not count unique rejected sets. Both counters bypass admission, so saturation cannot hide drops. The family label comes only from the fixed catalog or a host-admitted plugin family name, never from diagnostic label values. The exporter also logs one warning per affected family per process, including across exporter restarts.

    Drop counters reset when the exporter stops. Drops can reflect legitimate combinations of bounded labels as well as an upstream cardinality leak. Inspect the named family before changing its labels or budget. The exporter never raises its cap automatically; neither per-family ceilings nor the total cap promise complete coverage for arbitrarily many label combinations.

  </Accordion>
  <Accordion id="what-never-appears-in-prometheus-output" title="从未出现过的东西Prometheus输出">
    - prompt 文本、response 文本、工具输入、工具输出、系统 prompt
    - Talk 转录、音频负载、call id、room id、handoff token、turn id 以及原始 session id
    - raw 提供者请求 ID（仅适用于跨度上的有界散列 — 绝不适用于指标）
    - 会话密钥和会话 ID
    - 主机名、文件路径、密钥值

  </Accordion>
</AccordionGroup>

## <a id="promql-recipes"></a> PromQL 示例

```promql
# Gateway RPC requests per second by method
sum by (method) (rate(openclaw_gateway_rpc_requests_total[5m]))

# Raw outbound WebSocket event bytes per second by event, including fan-out
sum by (event) (rate(openclaw_gateway_ws_event_bytes_total[5m]))

# Post-codec outbound payload bytes per second by event
sum by (event) (rate(openclaw_gateway_ws_event_wire_bytes_total[5m]))

# p50 raw event frame size by event; use 0.90 for p90
histogram_quantile(0.50,
  sum by (event, le) (rate(openclaw_gateway_ws_event_frame_bytes[5m])))

# Model catalog calls per minute by source, view, and scope over ten minutes
60 * sum by (source, view, scope)
  (rate(openclaw_models_list_requests_total[10m]))

# Session list calls per minute by caller and request shape over ten minutes
60 * sum by (client_kind, source, caller_source, row_mode, filter)
  (rate(openclaw_sessions_list_requests_total[10m]))

# Cron list calls per minute by source and request shape over ten minutes
60 * sum by (source, scope, compact, page)
  (rate(openclaw_cron_list_requests_total[10m]))

# 95th percentile first-response latency by method
histogram_quantile(
  0.95,
  sum by (le, method) (rate(openclaw_gateway_rpc_first_response_seconds_bucket[5m]))
)

# 95th percentile operator request start-queue wait by method
histogram_quantile(
  0.95,
  sum by (le, method) (rate(openclaw_gateway_rpc_queue_wait_seconds_bucket[5m]))
)

# Tokens per second, split by provider
sum by (provider) (rate(openclaw_model_tokens_total[1m]))

# Spend (USD) over the last hour, by model
sum by (model) (increase(openclaw_model_cost_usd_total[1h]))

# 95th percentile model run duration
histogram_quantile(
  0.95,
  sum by (le, provider, model)
    (rate(openclaw_run_duration_seconds_bucket[5m]))
)

# Queue wait time SLO (95p under 2s)
histogram_quantile(
  0.95,
  sum by (le, lane) (rate(openclaw_queue_lane_wait_seconds_bucket[5m]))
) < 2

# Skill usage, split by bounded source
sum by (skill, source) (increase(openclaw_skill_used_total[24h]))

# Dropped Prometheus series (cardinality alarm)
increase(openclaw_prometheus_series_dropped_total[15m]) > 0

# Families losing new label sets (do not sum this with the aggregate counter)
sum by (family) (increase(openclaw_prometheus_family_series_dropped_total[15m])) > 0

# Completed windows whose maximum delay exceeded one second
increase(openclaw_gateway_event_loop_delay_max_seconds_count[5m])
  - increase(openclaw_gateway_event_loop_delay_max_seconds_bucket{le="1"}[5m])

# Seconds represented by exported event-loop windows
increase(openclaw_gateway_event_loop_observed_seconds_total[5m])

# Observed GC entries whose elapsed duration exceeded one second
increase(openclaw_gc_duration_seconds_count[5m])
  - increase(openclaw_gc_duration_seconds_bucket{le="1"}[5m])
```

Run, harness-run, model-call (including synthetic model turns), and message-dispatch
duration histograms preserve the existing bounds through 600 seconds and add
900, 1800, and 3600 seconds. Each label set expands into 22 scrape series.
Other duration histograms keep their existing bounds, except the totals-only
worker request and phase families described above.

百分位数仍然是基于桶的估计；一小时以上的观测值仍然仅落在 `+Inf` 中。升级无法恢复历史溢出样本的分布。在滚动升级期间，避免池化具有不同存储桶布局的实例，并在评估长期运行百分位数时使用仅包含新布局中的样本的查询窗口。

<Tip>
对于跨提供方仪表盘，优先使用 `gen_ai_client_token_usage`：它遵循 OpenTelemetry GenAI 语义约定，并且与非 OpenClaw GenAI 服务的指标保持一致。
</Tip>

## <a id="choosing-between-prometheus-and-opentelemetry-export"></a> 在 Prometheus 和 OpenTelemetry 导出之间进行选择

OpenClaw 独立支持这两种方式。你可以运行其中一种、两种都运行，或者都不运行。

<Tabs>
  <Tab id="diagnostics-prometheus" title="诊断-prometheus">
    - **拉取** 模式：Prometheus 抓取 `/api/diagnostics/prometheus`。
    - 不需要外部 collector。
    - 通过正常的 Gateway 认证进行认证。
    - 该方式仅提供指标（不包含 traces 或 logs）。
    - 适合已经标准化为 Prometheus + Grafana 的技术栈。

  </Tab>
  <Tab id="diagnostics-otel" title="诊断-otel">
    - **Push** 模型：OpenClaw 将 OTLP/HTTP 发送到收集器或 OTLP- 兼容后端。
    - 该方式包含指标、traces 和 logs。
    - 当您需要时，可通过 OpenTelemetry 收集器（`prometheus` 或 `prometheusremotewrite` 导出器）桥接到 Prometheus。
    - 完整目录请参见 [OpenTelemetry 导出](/gateway/opentelemetry)。

  </Tab>
</Tabs>

## <a id="troubleshooting"></a> 故障排查

<AccordionGroup>
  <Accordion id="empty-response-body" title="空响应体">
    - 检查配置中 `diagnostics.enabled` 是否未设置为 `false`（默认值为 `true`）。
    - 使用 `openclaw plugins list --enabled` 确认插件已启用并加载。
    - 生成一些流量；计数器和直方图只有在至少发生一次事件后才会输出行。

  </Accordion>
  <Accordion id="401-unauthorized" title="401/未经授权">
    该端点要求 Gateway operator 范围（`auth: "gateway"` 且 `gatewayRuntimeScopeSurface: "trusted-operator"`）。请使用 Prometheus 访问任何其他 Gateway operator 路由时所用的同一 token 或密码。没有公开的、无需认证的模式。
  </Accordion>
  <Accordion title="403 `missing scope: operator.read`">
    调用者已通过身份验证，但其有效操作员范围不包括`operator.read`。当诸如 `trusted-proxy` 之类的身份验证模式将抓取器映射到名为 [ 的角色 ](/gateway/operator-scopes)（其范围上限不包括读取）时，就会发生这种情况。授予爬虫角色 `operator.read`（或 `operator.write` / `operator.admin`，这暗示了这一点）。
  </Accordion>
  <Accordion id="openclaw-prometheus-series-dropped-total-is-climbing" title="`openclaw_prometheus_series_dropped_total` 正在攀登">
    A family ceiling or the hard total cap is full. Inspect `openclaw_prometheus_family_series_dropped_total` and the once-per-family warning to identify affected metrics. Check the family's label count and the total retained label sets. The exporter drops new label sets without rewriting them; unused capacity in other families does not block admission.
  </Accordion>
  <Accordion id="prometheus-shows-stale-series-after-a-restart" title="Prometheus 重启后显示陈旧的系列">
    插件只在内存中保留状态。Gateway 重启后，计数器会重置为零，而 gauge 会从其下次报告的值重新开始。请使用 PromQL 的 `rate()` 和 `increase()` 以正确处理重置。
  </Accordion>
</AccordionGroup>

## <a id="related"></a> 相关内容

- [诊断导出](/gateway/diagnostics) — 用于支持包的本地诊断 zip
- [健康状况和准备情况](/gateway/health) — `/healthz` 和 `/readyz` 检查
- [日志记录](/logging) — 基于文件的日志记录
- [OpenTelemetry 导出](/gateway/opentelemetry) — 用于跟踪、指标和日志的 OTLP 推送
