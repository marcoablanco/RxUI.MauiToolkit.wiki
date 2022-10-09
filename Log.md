## Log
Para que nos lleguen las analíticas a AppCenter, debemos indicarles las keys de la app en `AppCenter`. Este proceso se hace comunmente en el `OnStart()` de `App.xaml.cs`. Para ello, resolvemos `ILogService` en el constructor:

```csharp
public partial class App : Application
{
	private readonly ILogService logService;

	public App(ILogService logService)
	{
		this.logService = logService;
		...
	}
```

Y sobreescribimos el método `OnStart()` indicando nuestras claves:
```csharp
protected override void OnStart()
{
	base.OnStart();
	logService.SetAppCenterId("[iosId]", "[androidId]", "[uwpId]", "[macosId]"); ;
}
```


Como ya se ha comentado, el servicio de log ya configura los target `Debug` y `Console`, pero puede añadir otros mediante los NuGets de `Microsoft.Extensions.Logging`
