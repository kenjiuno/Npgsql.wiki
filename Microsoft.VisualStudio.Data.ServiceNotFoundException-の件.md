```
結論:
Microsoft.VisualStudio.Data.AdoDotNet
↓
Microsoft.VisualStudio.Data.Framework.AdoDotNet
```
 	
```
Microsoft.VisualStudio.Data.Host.dll!Microsoft.VisualStudio.Data.Host.GetService<Microsoft.VisualStudio.Data.Core.IVsDataProviderObjectFactory>(System.Guid serviceGuid, string errorMessage)	不明
>	Microsoft.VisualStudio.Data.Host.dll!Microsoft.VisualStudio.Data.Host.GetService<Microsoft.VisualStudio.Data.Core.IVsDataProviderObjectFactory>(System.Guid serviceGuid)	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataProvider.ProviderObjectFactory.get()	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataProvider.GetAssembly(System.Guid source, string assemblyString)	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataProvider.GetAssembly(string assemblyString)	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataProvider.GetString(string resourceId)	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataSource.DisplayName.get()	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataConnectionDialog.DataSourceCollection.CreateSource(System.Guid source, Microsoft.VisualStudio.Data.Core.IVsDataSource vsDataSource)	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataConnectionDialog.DataSourceCollection.Add(Microsoft.VisualStudio.Data.Core.IVsDataSource item)	不明
 	Microsoft.VisualStudio.Data.Package.dll!Microsoft.VisualStudio.Data.Package.DataConnectionDialog.AddSources(Microsoft.VisualStudio.Data.Services.DataConnectionDialogFilterCallback callback)	不明
 	Microsoft.VisualStudio.ServerExplorer.dll!Microsoft.VSDesigner.ServerExplorer.DataConnectionsNode.PromptForConnectionInfo(EnvDTE.Project project, System.Guid initialSource, ref System.Guid provider, ref string encryptedConnectionString)	不明
 	Microsoft.VisualStudio.ServerExplorer.dll!Microsoft.VSDesigner.ServerExplorer.DataConnectionsNode.PromptAndAddConnection(EnvDTE.Project project, System.Guid initialSource, System.Guid fixedProvider)	不明
 	Microsoft.VisualStudio.ServerExplorer.dll!Microsoft.VSDesigner.ServerExplorer.DataConnectionsNode.PromptAndAddConnection(EnvDTE.Project project)	不明
 	Microsoft.VisualStudio.ServerExplorer.dll!Microsoft.VSDesigner.ServerExplorer.DataConnectionsNode.PromptAndAddConnection()	不明
 	Microsoft.VisualStudio.ServerExplorer.dll!Microsoft.VSDesigner.ServerExplorer.ServerExplorerMenus.OnMenuAddConnection(object sender, System.EventArgs eevent)	不明
 	System.dll!System.ComponentModel.Design.MenuCommand.Invoke()	不明
 	System.dll!System.ComponentModel.Design.MenuCommand.Invoke(object arg)	不明
 	Microsoft.VisualStudio.Shell.14.0.dll!Microsoft.VisualStudio.Shell.OleMenuCommandService.Microsoft.VisualStudio.OLE.Interop.IOleCommandTarget.Exec(ref System.Guid commandGroup, uint nCmdId, uint nCmdExcept, System.IntPtr pIn, System.IntPtr vOut)	不明
 	Microsoft.VisualStudio.Shell.14.0.dll!Microsoft.VisualStudio.Shell.Package.Microsoft.VisualStudio.OLE.Interop.IOleCommandTarget.Exec(ref System.Guid guidGroup, uint nCmdId, uint nCmdExcept, System.IntPtr pIn, System.IntPtr vOut)	不明
 	[ネイティブからマネージへの移行]	
 	[マネージからネイティブへの移行]	
 	Microsoft.VisualStudio.Shell.14.0.dll!Microsoft.Internal.VisualStudio.PlatformUI.DataSource.Invoke(string verb, object pvaIn, out object pvaOut)	不明
 	Microsoft.VisualStudio.Shell.UI.Internal.dll!Microsoft.VisualStudio.PlatformUI.VsCommand.Execute(object parameter)	不明
 	PresentationFramework.dll!MS.Internal.Commands.CommandHelpers.CriticalExecuteCommandSource(System.Windows.Input.ICommandSource commandSource, bool userInitiated)	不明
 	PresentationFramework.dll!System.Windows.Controls.Primitives.ButtonBase.OnClick()	不明
 	PresentationFramework.dll!System.Windows.Controls.Button.OnClick()	不明
 	PresentationFramework.dll!System.Windows.Controls.Primitives.ButtonBase.OnMouseLeftButtonUp(System.Windows.Input.MouseButtonEventArgs e)	不明
 	PresentationCore.dll!System.Windows.UIElement.OnMouseLeftButtonUpThunk(object sender, System.Windows.Input.MouseButtonEventArgs e)	不明
 	PresentationCore.dll!System.Windows.Input.MouseButtonEventArgs.InvokeEventHandler(System.Delegate genericHandler, object genericTarget)	不明
 	PresentationCore.dll!System.Windows.RoutedEventArgs.InvokeHandler(System.Delegate handler, object target)	不明
 	PresentationCore.dll!System.Windows.RoutedEventHandlerInfo.InvokeHandler(object target, System.Windows.RoutedEventArgs routedEventArgs)	不明
 	PresentationCore.dll!System.Windows.EventRoute.InvokeHandlersImpl(object source, System.Windows.RoutedEventArgs args, bool reRaised)	不明
 	PresentationCore.dll!System.Windows.UIElement.ReRaiseEventAs(System.Windows.DependencyObject sender, System.Windows.RoutedEventArgs args, System.Windows.RoutedEvent newEvent)	不明
 	PresentationCore.dll!System.Windows.UIElement.OnMouseUpThunk(object sender, System.Windows.Input.MouseButtonEventArgs e)	不明
 	PresentationCore.dll!System.Windows.Input.MouseButtonEventArgs.InvokeEventHandler(System.Delegate genericHandler, object genericTarget)	不明
 	PresentationCore.dll!System.Windows.RoutedEventArgs.InvokeHandler(System.Delegate handler, object target)	不明
 	PresentationCore.dll!System.Windows.RoutedEventHandlerInfo.InvokeHandler(object target, System.Windows.RoutedEventArgs routedEventArgs)	不明
 	PresentationCore.dll!System.Windows.EventRoute.InvokeHandlersImpl(object source, System.Windows.RoutedEventArgs args, bool reRaised)	不明
 	PresentationCore.dll!System.Windows.UIElement.RaiseEventImpl(System.Windows.DependencyObject sender, System.Windows.RoutedEventArgs args)	不明
 	PresentationCore.dll!System.Windows.UIElement.RaiseTrustedEvent(System.Windows.RoutedEventArgs args)	不明
 	PresentationCore.dll!System.Windows.Input.InputManager.ProcessStagingArea()	不明
 	PresentationCore.dll!System.Windows.Input.InputManager.ProcessInput(System.Windows.Input.InputEventArgs input)	不明
 	PresentationCore.dll!System.Windows.Input.InputProviderSite.ReportInput(System.Windows.Input.InputReport inputReport)	不明
 	PresentationCore.dll!System.Windows.Interop.HwndMouseInputProvider.ReportInput(System.IntPtr hwnd, System.Windows.Input.InputMode mode, int timestamp, System.Windows.Input.RawMouseActions actions, int x, int y, int wheel)	不明
 	PresentationCore.dll!System.Windows.Interop.HwndMouseInputProvider.FilterMessage(System.IntPtr hwnd, MS.Internal.Interop.WindowMessage msg, System.IntPtr wParam, System.IntPtr lParam, ref bool handled)	不明
 	PresentationCore.dll!System.Windows.Interop.HwndSource.InputFilterMessage(System.IntPtr hwnd, int msg, System.IntPtr wParam, System.IntPtr lParam, ref bool handled)	不明
 	WindowsBase.dll!MS.Win32.HwndWrapper.WndProc(System.IntPtr hwnd, int msg, System.IntPtr wParam, System.IntPtr lParam, ref bool handled)	不明
 	WindowsBase.dll!MS.Win32.HwndSubclass.DispatcherCallbackOperation(object o)	不明
 	WindowsBase.dll!System.Windows.Threading.ExceptionWrapper.InternalRealCall(System.Delegate callback, object args, int numArgs)	不明
 	WindowsBase.dll!System.Windows.Threading.ExceptionWrapper.TryCatchWhen(object source, System.Delegate callback, object args, int numArgs, System.Delegate catchHandler)	不明
 	WindowsBase.dll!System.Windows.Threading.Dispatcher.LegacyInvokeImpl(System.Windows.Threading.DispatcherPriority priority, System.TimeSpan timeout, System.Delegate method, object args, int numArgs)	不明
 	WindowsBase.dll!MS.Win32.HwndSubclass.SubclassWndProc(System.IntPtr hwnd, int msg, System.IntPtr wParam, System.IntPtr lParam)	不明
```
