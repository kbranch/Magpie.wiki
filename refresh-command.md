Simply tells Magpie to refresh the UI. Usually sent after a batch of other messages where the `refresh` property was set to `false`, for performance.

Direction: autotracker -> Magpie

### Example
```
{
   "type":"refresh",
   "version":"1.0"
}
```