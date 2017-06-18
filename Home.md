Welcome to the UWPBank wiki!

Jun 18, 2017, Today, I try to use MvvmLight framework to replace the event handlers in the code behind, surprisingly I face many subtle problems. 

a. I need to deal with RelayCommands that executes an asynchronous action. There seems to be no such class like _AsyncRelayCommand_ in the MvvmLight Framework. Here is an article (https://msdn.microsoft.com/en-us/magazine/dn630647.aspx) for further reference.

b. I failed to use _InvokeCommandAction_ in Xaml.Behaviours Framework to convert a KeyDown event to a Command. The requirement is when user types [Enter] in a TextBox,  execute a RelayCommand. The difficulty is I failed to find a way to determine the Key code is [Enter] before invoking the RelayCommand.

c. Follow this link to utilise navigation service. http://www.joeljoseph.net/navigation-between-pages-using-mvvm-light-in-universal-windows-platform-uwp/
