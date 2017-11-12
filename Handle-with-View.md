## Basic usage

```c#
[HttpPost]
[TypeFilter(typeof(HandleInvalidModelWithViewActionFilterAttribute))]
public IActionResult Create(CreateViewModel model)
{
   // ...
   return View(model);
}
```

When posted `CreateViewModel` is not valid, `Create` action method returns `Create` view passed in `CreateViewModel`.

## Custom ViewModelInitializer

In some scenario, some of the `ViewModel`'s properties needs to be initialized before sending to client. For example list of possible select values (`IEnumerable<SelectListItem>`). To target this case, we can provide custom `IViewModelInitializer`.

having *CreateViewModel.cs*

```c#
public class CreateViewModel
{
   public int Age { get; set; }

   public IEnumerable<SelectListItem> AgeSelectListItems { get; set; }
}
```

let's define custom initializer for `CreateViewModel`

*CreateViewModelInitializer .cs*

```c#
public class CreateViewModelInitializer : IViewModelInitializer
{
   public object Initialize(object viewModel)
   {
         var createViewModel = (CreateViewModel)viewModel;
         createViewModel.AgeSelectListItems = new List<SelectListItem>
        {
            new SelectListItem {Value = 1.ToString(), Text = 1.ToString()},
            new SelectListItem {Value = 2.ToString(), Text = 2.ToString()},
            new SelectListItem {Value = 3.ToString(), Text = 3.ToString()},
            new SelectListItem {Value = 4.ToString(), Text = 4.ToString()},
            new SelectListItem {Value = 5.ToString(), Text = 5.ToString()},
        };

       return createViewModel;
   }
}
```

First we should register CreateViewModelInitializer as a service in `Startup.ConfigureServices` method

```c#
services.AddScoped<CreateViewModelInitializer>();
```

Then pass `CreateViewModelInitializer` to `HandleInvalidModelWithViewActionFilterAttribute` as a parameter

```c#
[HttpPost]
[TypeFilter(typeof(HandleInvalidModelWithViewActionFilterAttribute),
   Arguments = new object[]
   {
      typeof(CreateViewModelInitializer)
   })]
public IActionResult Create(CreateViewModel model)
{
   // ...
   return View(model);
}
```

Now `HandleInvalidModelWithViewActionFilter` will invoke `CreateViewModelInitializer.Initialize` method.

*Tips*
- Note that `CreateViewModelInitializer` component is reusable and we can reuse it in `GET` Create action and/or in `POST` Create method later on if we decide to return `Create` view again.

```c#
private readonly CreateViewModelInitializer _createViewModelInitializer;

public DemoController(CreateViewModelInitializer createViewModelInitializer)
       => _createViewModelInitializer = createViewModelInitializer;

[HttpGet]
public IActionResult Create()
    => View(_createViewModelInitializer.Initialize(new CreateViewModel()));

[HttpPost]
[TypeFilter(typeof(HandleInvalidModelWithViewActionFilterAttribute),
   Arguments = new object[]
   {
      typeof(CreateViewModelInitializer)
   })]
public IActionResult Create(CreateViewModel model)
{
   // create method failed
   return View(_createViewModelInitializer.Initialize(model));
}
```





