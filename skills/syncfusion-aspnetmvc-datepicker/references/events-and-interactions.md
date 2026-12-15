# Events & Interactions — DatePicker (ASP.NET MVC)

The DatePicker supports events such as `Created`, `Change`, `Open`, `Close`, `Focus`, and `Blur` which can be wired using `Events()` or by using `Html.Raw` to register handlers.

## Example: Change handler

In view:

```html
<input id="dp" />
<script>
function onDateChange(args){
    console.log('New value:', args.value);
}
</script>
@Html.EJS().DatePicker("dp").Change("onDateChange").Render()
```

## Dependent pickers
Use change events to update min/max of other pickers (Start/End pattern).

## Focus and Keyboard
Ensure keyboard navigation is tested and accessible.
