## ViewModels

Este NuGet está a favor de evitar el uso de `Reflection` en la inyección de dependencias (siempre que sea posible). Para facilitar su construcción en el `Func<IServiceProvider, TService> implementationFactory`, los constructores de `RxBaseViewModel`, `RxBasePageViewModel` y `RxBaseContentPage<TViewModel>` no pide por inyección distintos servicios, sino el `IServiceProvider` para poder resolverlos él evitando la construcción por tipos.

Por ejemplo:
- Registro de nuestro `ViewModel`:
```csharp
// yes
builder.Services.AddTransient(s => new LoginViewModel(s));

// no
builder.Services.AddTransient<LoginViewModel>();
```
- Constructor de nuestro `ViewModel`:
```csharp
public LoginViewModel(IServiceProvider serviceProvider) : base(serviceProvider)
{
}
```

> El uso de `RxBaseContentPage<TViewModel>` exige el registro del `ViewModel` en el `IServiceProvider`.
