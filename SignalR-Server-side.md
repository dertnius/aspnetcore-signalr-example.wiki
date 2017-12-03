Welcome to the aspnetcore-signalr-example wiki!

## aspnetcore 2.0 project using alpha version of signalr

```<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.SignalR" Version="1.0.0-alpha1-final" />
    <PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.0" />
  </ItemGroup>
</Project>
```

**1) Changes on `startup.cs`**

1) `On Startup.cs`

```
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;

namespace signalr_chat
{
    public class Startup
    {
        // This method gets called by the runtime. Use this method to add services to the container.
        // For more information on how to configure your application, visit https://go.microsoft.com/fwlink/?LinkID=398940
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddCors(options =>
            {
                options.AddPolicy("fiver",
                policy => policy.AllowAnyHeader().AllowAnyOrigin().AllowAnyMethod());

            });
            services.AddSignalR();
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            app.UseDeveloperExceptionPage();
            app.UseCors("fiver");

            app.UseSignalR(routes =>  // <-- SignalR
            {
                routes.MapHub<ReportsPublisher>("reportsPublisher");
            });
        }
    }
}
```

***

## Adding Signal with Cors.

**_services.AddCors_**:
[About CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

**_services.AddSignalR_**

**_app.UseSignalR_**: add the routes and the service used. **Name is important!!!**, will be used by the client.

```
app.UseSignalR(routes =>  // <-- SignalR
    {
         routes.MapHub<ReportsPublisher>("reportsPublisher");
    });
```
***




