# EventBridge Schedules

All schedules use the **Asia/Kolkata** time zone, the **default** schedule group and a flexible time window of **Off**. Region: `eu-west-1`.

## 1. Start schedule

| Setting | Value |
|---|---|
| Name | `Employee-VM-Sched` |
| Cron | `cron(0 6,9,13,18,22 ? * MON-FRI *)` |
| Target | AWS Lambda → Invoke → `Employee-VM-Scheduler` |
| Payload | empty |

| Time (IST) | VM that starts |
|---|---|
| 06:00 | Employee2 (morning shift) |
| 09:00 | Employee4 |
| 13:00 | Employee3 (afternoon shift) |
| 18:00 | Employee1 |
| 22:00 | Employee2 and Employee3 (night shifts) |

## 2. Stop schedulers

There is one scheduler for each VM. Each one calls the EC2 `StopInstances` API directly.

| Setting | Value |
|---|---|
| Target | All APIs → Amazon EC2 → StopInstances |
| Execution role | `EventBridgeEC2StopSchedulerRole` |
| Days | Monday to Saturday (Friday night shifts end on Saturday morning) |

| Scheduler | Cron | VM stops at (IST) |
|---|---|---|
| `Stop-Employee1` | `cron(0 2 ? * MON-SAT *)` | 02:00 |
| `Stop-Employee2` | `cron(0 2,9 ? * MON-SAT *)` | 02:00, 09:00 |
| `Stop-Employee3` | `cron(0 1,17 ? * MON-SAT *)` | 01:00, 17:00 |
| `Stop-Employee4` | `cron(0 17 ? * MON-SAT *)` | 17:00 |

### Target input

Each scheduler holds the instance ID of its own VM. The parameter name must be written exactly as `InstanceIds`.

`Stop-Employee1`
```json
{ "InstanceIds": ["<INSTANCE_ID_OF_EMPLOYEE1_VM>"] }
```

`Stop-Employee2`
```json
{ "InstanceIds": ["<INSTANCE_ID_OF_EMPLOYEE2_VM>"] }
```

`Stop-Employee3`
```json
{ "InstanceIds": ["<INSTANCE_ID_OF_EMPLOYEE3_VM>"] }
```

`Stop-Employee4`
```json
{ "InstanceIds": ["<INSTANCE_ID_OF_EMPLOYEE4_VM>"] }
```

## 3. Stop times at a glance

| Time (IST) | VM that stops |
|---|---|
| 01:00 | Employee3 (night shift ends) |
| 02:00 | Employee1 and Employee2 (night shifts end) |
| 09:00 | Employee2 (morning shift ends) |
| 17:00 | Employee3 and Employee4 |

## Notes

- The stop schedulers need instance IDs because `StopInstances` cannot select VMs by tag. The IAM policy still limits the role to instances tagged `AutoSchedule = Enabled`.
- When a shift changes, update that employee's stop scheduler cron and the start list in the Lambda code (`EMPLOYEE_SCHEDULE`).
- A VM restarted after its scheduled stop is stopped by the CloudWatch idle alarm, not by the scheduler.
