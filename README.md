# Employee VM Scheduling and Cost Optimization

Automatic start and stop of employee EC2 instances on AWS using Lambda, EventBridge Scheduler and CloudWatch.

**Done by:** Mrunal Palve (Roll No: 14)

## Problem

Companies give each employee their own virtual machine, but employees work different shifts, some in two parts of the day and some overnight. Keeping every VM running 24 hours a day wastes money. This project starts and stops each VM according to the employee's shift.

## Features

- Starts each VM when the employee's shift begins (Monday to Friday).
- Stops each VM when the shift ends (Monday to Saturday, because Friday night shifts end on Saturday morning).
- Supports split shifts and overnight shifts.
- Keeps VMs stopped at weekends.
- Stops idle VMs automatically using CloudWatch alarms.
- Only touches VMs tagged `AutoSchedule = Enabled`.

## Architecture

| Part | Service | What it does |
|---|---|---|
| Auto start | EventBridge Scheduler + Lambda | The schedule `Employee-VM-Sched` runs the Lambda function at each shift start. The function finds VMs by tag and starts them. |
| Auto stop | EventBridge Scheduler (4 schedulers) | `Stop-Employee1` to `Stop-Employee4` call the EC2 `StopInstances` API directly at each shift end. |
| Idle stop | CloudWatch alarms | One alarm per VM stops it when CPU stays at or below 0.2% for 30 minutes. |
| Permissions | IAM | One role for the Lambda function and one role shared by the stop schedulers. |

## Employee shifts

| Employee | Working schedule | Hours per day |
|---|---|---|
| Employee 1 | 6 PM – 2 AM | 8 |
| Employee 2 | 6 AM – 9 AM and 10 PM – 2 AM | 7 |
| Employee 3 | 1 PM – 5 PM and 10 PM – 1 AM | 7 |
| Employee 4 | 9 AM – 5 PM | 8 |

## Setup summary

Full steps with screenshots are in [`docs/`](docs/).

1. **Network:** create a VPC (`10.0.0.0/16`) with a public and a private subnet in `eu-west-1a`.
2. **Instances:** launch four `t3.micro` instances and add the tags `Name`, `Employee`, `AutoSchedule` and `Schedule`.
3. **Lambda role:** create `Employee-VM-Lambda-Role` with permission to describe and start tagged instances.
4. **Lambda function:** deploy `Employee-VM-Scheduler` (code in [`lambda/`](lambda/)).
5. **Start schedule:** create `Employee-VM-Sched` with `cron(0 6,9,13,18,22 ? * MON-FRI *)` in the `Asia/Kolkata` time zone.
6. **Stop role:** create `EventBridgeEC2StopSchedulerRole` (trust and permission policies in [`iam/`](iam/)).
7. **Stop schedulers:** create one scheduler per VM:

| Scheduler | Cron expression (Asia/Kolkata) | Stops |
|---|---|---|
| Stop-Employee1 | `cron(0 2 ? * MON-SAT *)` | 02:00 |
| Stop-Employee2 | `cron(0 2,9 ? * MON-SAT *)` | 02:00, 09:00 |
| Stop-Employee3 | `cron(0 1,17 ? * MON-SAT *)` | 01:00, 17:00 |
| Stop-Employee4 | `cron(0 17 ? * MON-SAT *)` | 17:00 |

   Each scheduler uses the target **All APIs → Amazon EC2 → StopInstances** with this input:

   ```json
   { "InstanceIds": ["<instance ID of that employee's VM>"] }
   ```

8. **Idle alarms:** create four CloudWatch alarms (`idle-stop-Employee1` to `idle-stop-Employee4`) with the action *Stop the instance*.

## Repository structure

```
employee-vm-scheduling/
├── README.md
├── lambda/            Lambda function for auto start
├── iam/               IAM trust and permission policies
├── scheduler/         Cron expressions and StopInstances inputs
└── docs/              Project documentation and screenshots
```

## Cost saving

| | Always on | With the schedule |
|---|---|---|
| VM running hours per week | 672 | 150 |

That is about **78% fewer running hours** every week. The stop schedulers make six EC2 API calls a day, which stays within the EventBridge Scheduler free tier.

## Notes

- Region: Europe (Ireland), `eu-west-1`.
- All schedules use the `Asia/Kolkata` time zone.
- To change a shift, update the start list in the Lambda code, the cron hours of that employee's stop scheduler, and the `Schedule` tag.
- A VM restarted after its scheduled stop is stopped by the idle alarm, not by the scheduler.
- Replace `<ACCOUNT_ID>` and `<INSTANCE_ID>` in the policy and scheduler files with your own values before using them.

## Technologies

AWS EC2, Lambda (Python), EventBridge Scheduler, CloudWatch, IAM, VPC.
