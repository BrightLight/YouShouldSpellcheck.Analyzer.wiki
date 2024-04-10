Welcome to the YouShouldSpellcheck.Analyzer wiki!

This analyzer can be used in two "modes". If you want it to not only spellcheck but also do grammar analysis you can setup a local(!) [LanguageTool](https://languagetool.org/) server. If that's not available the analyzer will automatically fallback to only doing spellcheck analysis via Hunspell (or to be more precise: via [WeCantSpell: Hunspell](https://github.com/aarondandy/WeCantSpell.Hunspell), which is *"a port of Hunspell v1 for .NET, .NET Standard, and .NET Core."*)

Setting up a [[local LanguageTool server|Setting-up-a-local-LanguageTool-server-for-Windows]] on Windows

Documentation regarding [[how to write tests for analyzers]].