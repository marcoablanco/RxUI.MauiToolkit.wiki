## LogService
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

## LoadingService

El servicio de loading está diseñado para gestionar las tareas de forma independiente en cada ViewModel. Se recomienda resolver el servicio bajo la categoría del ViewModel tanto en la View, como en el ViewModel. Constructores de ejemplo:

```csharp
public LoginViewModel(IServiceProvider serviceProvider) : base(serviceProvider)
{
	loadingService = serviceProvider.GetRequiredService<ILoadingService<LoginViewModel>>();
}
```
```csharp
public LoginPage(IServiceProvider serviceProvider) : base(serviceProvider)
{
	loadingService = serviceProvider.GetRequiredService<ILoadingService<LoginViewModel>>();

	InitializeComponent();
}
```

De esta forma ambos estaría usando la misma instancia del servicio, pero se crearían nuevas para distintas pantallas o controles. Esta misma resolución puede hacerse con `ILoadingService<TCategory>`.
También podemos resolver el servicio sin párametro genérico y usaríamos la misma instancia en toda la aplicación.