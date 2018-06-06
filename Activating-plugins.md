By default, plugins are not enabled for your web application. To enable them, you must override the [OnConfigurePlugins](Emmaliya.Web.Application.OnConfigurePlugins) method to add new instances of whatever plugins you wish to use.

~~~~~~c#
uses Emmaliya.Web;

public class MyApplication : Emmaliya.Web.Application<MyApplicationUser>
{

    protected overrides void OnConfigurePlugins(List<Plugin<MyApplicationUser>> plugins)
    {
        plugins.Add(new Plugins.Bootstrap4<MyApplicationUser>());
    }

}

~~~~~~

~~~~~~vb
Imports Emmaliya.Web

Public Class MyApplication
    Inherits Emmaliya.Web.Application(Of MyApplicationUser)

    Protected Overrides Sub OnConfigurePlugins(plugins As List(Of Plugin(Of MyApplicationUser)))
        plugins.Add(New Plugins.Bootstrap4(Of MyApplicationUser)())
    End Sub

End Class

~~~~~~

