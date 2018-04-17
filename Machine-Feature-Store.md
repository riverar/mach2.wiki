# __WIL_WNF_WIL_MACHINE_FEATURE_STORE

## Header

| Offset  | Size | Description                 |
| ------  | ---- | -----------                 |
| 0       | 4    | Length of stored data       |
| 4       | 1    | Version Major               |
| 5       | 1    | Version Minor               |
| 6       | 2    | Feature count               |
| 8       | 2    | Feature Usage Trigger count |
| 10      | 4    | Session Properties          |
| 14      | 4    | Properties                  |
| | | [Features]                               |
| | | [Feature Usage Triggers]                 |

## Features

| Offset  | Size | Description        |
| ------  | ---- | -----------        |
| 0       | 4    | Feature ID         |
| 4       | 4    | Feature Properties |
| 8       | 4    | Feature Payload    |

## Feature Usage Triggers

| Offset  | Size  | Description            |
| ------  | ----  | -----------            |
| 0       | 4     | Feature ID             |
| 4       | 8     | Trigger                |
| 12      | 2     | Service Reporting Kind |
| 14      | 2     | Unused                 |
