In some scenarios, in response to invalid `ModelState`, we need to return `Json`. To address this case we can use `HandleInvalidModelWithJsonActionFilterAttribute`.

## Basic usage

```c#
[HttpPost]
[TypeFilter(typeof(HandleInvalidModelWithJsonActionFilterAttribute))]
public IActionResult Create(CreateViewModel model)
       => Json(new { success = true });
```

When posted `CreateViewModel` is not valid, `Create` action method returns following `Json`

```json
{ "success" : false, "errors" : ["validation error 1", "validation error 2"] }
```

## Custom IJsonResultFormatter

default `Json` format may not fit into format which client code expects. To target this case, we can define custom `IJsonResultFormatter` and provide custom format to returned `Json`.

`CustomJsonResultFormatter.cs`

```c#
public class CustomJsonResultFormatter : IJsonResultFormatter
{
   public JsonResult Format(object viewModel, ModelStateDictionary modelState)
    => new JsonResult(new
    {
        isSuccessful = false,
        errorMessages = modelState.Errors()
    });
}
```

First we should register `CustomJsonResultFormatter`  in `Startup.ConfigureServices` method

```c#
services.AddScoped<CustomJsonResultFormatter>();
```

Then pass `CustomJsonResultFormatter` to `HandleInvalidModelWithJsonActionFilterAttribute` as a parameter

```c#
[HttpPost]
[TypeFilter(typeof(HandleInvalidModelWithJsonActionFilterAttribute), Arguments = new object[]
{
    typeof(CustomJsonResultFormatter)
})]
public IActionResult Create(CreateViewModel model)
       => Json(new { success = true });
```

Now, when posted `CreateViewModel` is not valid, `Create` action method returns following `Json`

```json
{ "isSuccessful" : false, "errorMessages" : ["validation error 1", "validation error 2"] }
```



