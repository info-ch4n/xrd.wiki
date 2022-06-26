To develop a plugin, you will need to have (at least) some experience with FFI in (again, at least) Rust.<br/>
If you don't know what any of this means, or if someone linked you here, go ahead and download the plugin and throw it into a directory named `plugins`. The plugins directory should have come with xrd itself. xrd will then automatically detect the plugin on next launch.<br/>
<br/>
## PREPARING THE KRABBY PATTY.. I MEAN PLUGIN
If you're here for developing plugins, great!<br/>
If not, STOP HERE, DO NOT PASS GO, DO NOT COLLECT $200, AND<br/>
**MOST DEFINITELY** DO NOT FILE ISSUES ABOUT SOMEONE ELSE'S PLUGIN IN THIS REPOSITORY.<br/>
Anyways, to get started, you'll want to develop your plugin in a dylib form-factor (you should know at least what dylib means).<br/>
The plugin's entry point should not have its name mangled, and should be named `execute`.<br/>
If you don't want your plugin to break after the first iteration, make sure it infinitely loops.<br/>
Don't worry, the interrupt key will take care of the rest when you want to shut down your controller.<br/>
If you'd like to use the `TcpStream` object handed to you in a language other than Rust, you'll have to somehow convert it using some sort of dark magic I have no clue of. Good luck in that case...<br/>
Otherwise, you can `use std::net::TcpStream` to import the `Conn` object, and then do `<conn>.0.try_clone().unwrap()` to convert it into a usable `TcpStream` object.<br/>
