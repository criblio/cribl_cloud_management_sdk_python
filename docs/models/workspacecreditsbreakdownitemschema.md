# WorkspaceCreditsBreakdownItemSchema


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           | Example                                                               |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `date_`                                                               | [date](https://docs.python.org/3/library/datetime.html#date-objects)  | :heavy_check_mark:                                                    | Date when the <code>credits</code> were consumed, in ISO 8601 format. | 2025-11-01 00:00:00 +0000 UTC                                         |
| `credits`                                                             | *float*                                                               | :heavy_check_mark:                                                    | Number of credits that the Workspace consumed on <code>date</code>.   | 42150.5                                                               |