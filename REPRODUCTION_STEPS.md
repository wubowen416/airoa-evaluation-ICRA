# REPRODUCTION_STEPS — Team 30

## 1. Overview

| Item | Value |
|---|---|
| Model summary | pi05 finetuned on full data for 2 epochs |
| Framework | OpenPI (pytorch) |
| Repository | `https://github.com/wubowen416/airoa-evaluation-ICRA` |
| Branch | `feat/policy-v1` |
| Commit hash | none |
| Checkpoint S3 path | `s3://airoa-icra-team-30/checkpoints/v1/` |
| Expected VRAM | (e.g. ~9 GB) |

---

## 2. Prerequisites

- NVIDIA GPU with ≥ 16 GB VRAM (**Blackwell-compatible**: RTX 5070 Ti / compute 12.0)
- Docker Engine + Docker Compose v2
- NVIDIA Container Toolkit
- External credentials required (e.g. `HF_TOKEN`, S3 credentials)? none required

---

## 3. Reproduction Steps

### 3.1 Clone and checkout

```bash
git clone https://github.com/wubowen416/airoa-evaluation-ICRA.git
cd airoa-evaluation-ICRA
git checkout feat/policy-v1
```

### 3.2 Download checkpoint

```bash
mkdir -p checkpoints/v1
aws --profile r2 --endpoint-url https://eabeb2a5516ef53a191452e5714fc16b.r2.cloudflarestorage.com \
    s3 sync s3://airoa-icra-team-30/checkpoints/v1/ checkpoints/v1/
```

### 3.3 Environment variables

```bash
export POLICY_CHECKPOINT_PATH=$(pwd)/checkpoints/v1
export POLICY_PYTORCH_DEVICE=cuda
export POLICY_CONFIG_NAME=pi05_airoa_v1
```

### 3.4 Start containers

```bash
./RUN-DOCKER-CONTAINER.sh up
```

### 3.5 Verify

```bash
# Wait for the policy server to be ready:
until curl -s http://localhost:8000/healthz 2>/dev/null | grep -q OK; do sleep 5; done
echo "READY"

# GPU usage sanity check:
nvidia-smi --query-gpu=memory.used,memory.free --format=csv

# Output of the above
# memory.used [MiB], memory.free [MiB]
# 7607 MiB, 16475 MiB
```

### 3.6 Stop

```bash
./RUN-DOCKER-CONTAINER.sh down
```

## 4. Files modified relative to the base repo

None


## 5. Important notes

Anything the evaluator must know that is not obvious from the commands above. Examples:

- (e.g. "first startup takes ~2 min due to weight loading")
- (e.g. "tokenizer is bundled at `<path>`, no `HF_TOKEN` required")
- (e.g. "model compile is disabled to avoid 300s first-inference timeout")

### Not reproducible error in server container

The following error sometimes appears at the first time `roslaunch hsr_policy_client hsr_policy_client.launch` is executed:

```
...
[INFO] [1777618932.627416]: Connected to policy server. metadata={'config_name': 'pi05_airoa_v1', 'checkpoint_dir': '/policy_checkpoint', 'server_host': '0.0.0.0', 'server_port': 8000}

Traceback (most recent call last):
  File "/root/catkin_ws/src/hsr_policy_client/scripts/hsr_policy.py", line 1238, in <module>
    main()
  File "/root/catkin_ws/src/hsr_policy_client/scripts/hsr_policy.py", line 1171, in main
    action = policy.act(obs)
             ^^^^^^^^^^^^^^^
  File "/root/catkin_ws/src/hsr_policy_client/scripts/hsr_policy.py", line 812, in act
    raw_action_chunk = np.asarray(self.policy.infer(policy_input)["actions"], dtype=np.float32)
                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/packages/policy-client/src/policy_client/websocket_client_policy.py", line 47, in infer
    response = self._ws.recv()
               ^^^^^^^^^^^^^^^
  File "/home/policy/.venv/lib/python3.11/site-packages/websockets/sync/connection.py", line 338, in recv
    raise self.protocol.close_exc from self.recv_exc
websockets.exceptions.ConnectionClosedError: sent 1011 (internal error) keepalive ping timeout; no close frame received
[INFO] [1777618342.916634]: Inference stats: no inference calls recorded.
[hsr_policy_client-2] process has died [pid 152, exit code 1, cmd /root/catkin_ws/src/hsr_policy_client/scripts/hsr_policy.py __name:=hsr_policy_client __log:=/root/.ros/log/2fb12fa6-452a-11f1-973e-107c61b72e9f/hsr_policy_client-2.log].
log file: /root/.ros/log/2fb12fa6-452a-11f1-973e-107c61b72e9f/hsr_policy_client-2*.log
```

This looks like there are errors in the server. However, the server container behaves normally, showing no error message. The following shows the output:

```
INFO:root:Loading model...
INFO:openpi:train_config: TrainConfig(name='pi05_airoa_v1', project_name='openpi', exp_name=<PropagatingMissingType id='139318910203984'>, model=Pi0Config(action_dim=32, action_horizon=16, max_token_len=200, dtype='bfloat16', paligemma_variant='gemma_2b', action_expert_variant='gemma_300m', pi05=True, discrete_state_input=True), weight_loader=CheckpointWeightLoader(params_path='gs://openpi-assets/checkpoints/pi05_base/params'), pytorch_weight_path=None, pytorch_training_precision='bfloat16', pytorch_sample_data=False, lr_schedule=CosineDecaySchedule(warmup_steps=1000, peak_lr=2.5e-05, decay_steps=30000, decay_lr=2.5e-06), optimizer=AdamW(b1=0.9, b2=0.95, eps=1e-08, weight_decay=1e-10, clip_gradient_norm=1.0), ema_decay=0.99, freeze_filter=Nothing(), data=LeRobotHSRDataConfig(repo_id=<PropagatingMissingType id='139318910203984'>, assets=AssetsConfig(assets_dir=None, asset_id='v1'), base_config=DataConfig(repo_id=None, asset_id=None, norm_stats=None, repack_transforms=Group(inputs=(), outputs=()), data_transforms=Group(inputs=(), outputs=()), model_transforms=Group(inputs=(), outputs=()), use_quantile_norm=False, action_sequence_keys=('actions',), prompt_from_task=True, rlds_data_dir=None, action_space=None, filter_dict_path=None), default_prompt=None, adapt_to_pi=True, action_sequence_keys=('action.state_diff', 'action.relative'), action_mode='relative', convert_gripper=False, base_action_dim=3), assets_base_dir='./assets', checkpoint_base_dir='./checkpoints', seed=42, batch_size=32, num_workers=2, num_train_steps=30000, log_interval=100, save_interval=1000, keep_period=5000, overwrite=False, resume=False, wandb_enabled=True, policy_metadata=None, fsdp_devices=1)
INFO:root:Norm stats not found in /workspace/assets/pi05_airoa_v1/v1, skipping.
INFO:root:Loaded norm stats from /policy_checkpoint/assets/v1
INFO:root:Serving policy config=pi05_airoa_v1 checkpoint=/policy_checkpoint on 0.0.0.0:8000
INFO:websockets.server:server listening on 0.0.0.0:8000
INFO:websockets.server:connection open
INFO:runtime_core.websocket_policy_server:Connection from ('127.0.0.1', 53274) opened
INFO:runtime_core.websocket_policy_server:Connection from ('127.0.0.1', 53274) closed
```

Thus, it is likely some connetion issues, but I was not able to debug this.

As a work around, when this happened, use `ctrl+c` to terminate and re-execute.

## 6. Checkpoint file layout

```
v1
├── assets
│   └── v1
│       └── norm_stats.json
└── model.safetensors
```

Total size: 7.0 GB

## 7. Smoke test expected output

Copy 1–3 log lines from your own successful run so the evaluator knows what "working" looks like:

```
[INFO] [1777618932.627416]: Connected to policy server. metadata={'config_name': 'pi05_airoa_v1', 'checkpoint_dir': '/policy_checkpoint', 'server_host': '0.0.0.0', 'server_port': 8000}
[INFO] [1777618970.000465]: Action executed.
[INFO] [1777618970.001404]: Language instruction: Grasp the apple.
[INFO] [1777618970.002120]: Action: [ 5.20430257e-01 -8.90615122e-01  1.51378554e-01  3.48555636e-01
  6.88619968e-01  1.70971781e-01 -5.74794840e-02  1.14976836e+00
  3.20163490e-05 -7.81355411e-05 -2.51522782e-04]
[INFO] [1777618970.098278]: Action executed.
[INFO] [1777618970.100016]: Language instruction: Grasp the apple.
[INFO] [1777618970.101544]: Action: [-2.97794101e-01  2.67446873e-03 -1.27032381e-01 -4.38733581e-01
  3.87805586e-01  1.69491127e-01 -8.86001017e-01 -1.51919587e-01
 -1.21847719e-04  4.24929965e-07  9.85878887e-06]
```

## 8. Contact

- Team: GRP
- Representative: Bowen Wu <bowen.wu@riken.jp>
- Submission date: 2026-05-01
