Para inicializar el paquete usamos `.InitRxToolkit()`, que encontraremos en el namespace `RxUI.MauiToolkit.Configuration`, como método de extensión de `MauiAppBuilder` cuando creamos nuestra `MauiApp`:

```csharp
public static MauiApp CreateMauiApp()
{
	var builder = MauiApp.CreateBuilder()
			     .UseMauiApp<App>()
			     .InitRxToolkit();
	...

	return builder.Build();
}
```

Esto añadirá los target `Debug` y `Console` al servicio de Log, así como la inicialización del resto de servicios del Nuget.