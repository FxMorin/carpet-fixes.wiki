# Carpet FixesDownloading https://services.gradle.org/distributions/gradle-7.3-bin.zip
...........10%...........20%...........30%...........40%...........50%...........60%...........70%...........80%...........90%...........100%

Welcome to Gradle 7.3!

Here are the highlights of this release:
 - Easily declare new test suites in Java projects
 - Support for Java 17
 - Support for Scala 3

For more details see https://docs.gradle.org/7.3/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)

> Configure project :
Fabric Loom: 0.12.56
Processing file: minecraft-project-@-merged-named.jar
:remapping 3 mods (TinyRemapper, intermediary -> named)
Loom is applying dependency data manually to publications instead of using a software component (from(components["java"])). This is deprecated and will be removed in Loom 0.13.

> Task :compileJava

> Task :processResources
> Task :classes
> Task :generateDLIConfig
> Task :generateLog4jConfig
> Task :generateRemapClasspath
> Task :configureLaunch

> Task :runServer
[19:48:06] [main/INFO] (FabricLoader/GameProvider) Loading Minecraft 1.20 with Fabric Loader 0.14.19
[19:48:06] [main/INFO] (FabricLoader) Loading 7 mods:
	- carpet 1.4.112+v230608
	- carpet-fixes 1.20-1.16.0
	- com_github_llamalad7_mixinextras 0.2.0-beta.9
	- conditional-mixin 0.3.1
	- fabricloader 0.14.19
	- java 17
	- minecraft 1.20
[19:48:07] [main/INFO] (FabricLoader/Mixin) SpongePowered MIXIN Subsystem Version=0.8.5 Source=file:/home/runner/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.12.4+mixin.0.8.5/e13b4069fe3555969811d4474f78576c707bbe1c/sponge-mixin-0.12.4+mixin.0.8.5.jar Service=Knot/Fabric Env=SERVER
[19:48:07] [main/INFO] (FabricLoader/Mixin) Loaded Fabric development mappings for mixin remapper!
[19:48:07] [main/INFO] (FabricLoader/Mixin) Compatibility level set to JAVA_17
[19:48:15] [main/ERROR] (Minecraft) Failed to start the minecraft server
java.lang.RuntimeException: Could not execute entrypoint stage 'server' due to errors, provided by 'carpet-fixes'!
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.lambda$invoke0$0(EntrypointUtils.java:51) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.util.ExceptionUtil.gatherExceptions(ExceptionUtil.java:33) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.invoke0(EntrypointUtils.java:49) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.invoke(EntrypointUtils.java:35) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.game.minecraft.Hooks.startServer(Hooks.java:63) ~[fabric-loader-0.14.19.jar:?]
	at net.minecraft.server.Main.main(Main.java:112) ~[minecraft-project-@-merged-named.jar:?]
	at net.fabricmc.loader.impl.game.minecraft.MinecraftGameProvider.launch(MinecraftGameProvider.java:462) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.launch.knot.Knot.launch(Knot.java:74) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.loader.impl.launch.knot.KnotServer.main(KnotServer.java:23) ~[fabric-loader-0.14.19.jar:?]
	at net.fabricmc.devlaunchinjector.Main.main(Main.java:86) ~[dev-launch-injector-0.2.1+build.8.jar:?]
Caused by: java.lang.NullPointerException: No language key provided for carpet-fixes.rule.optimizedRecipeManager.desc
	at java.util.Objects.requireNonNull(Objects.java:235) ~[?:?]
	at carpet.settings.ParsedRule.<init>(ParsedRule.java:253) ~[fabric-carpet-1.20-1.4.112+v230608.jar:?]
	at carpet.settings.ParsedRule.of(ParsedRule.java:162) ~[fabric-carpet-1.20-1.4.112+v230608.jar:?]
	at carpet.api.settings.SettingsManager.parseSettingsClass(SettingsManager.java:211) ~[fabric-carpet-1.20-1.4.112+v230608.jar:?]
	at carpetfixes.helpers.CarpetRulePrinter.onInitializeServer(CarpetRulePrinter.java:28) ~[main/:?]
	at net.fabricmc.loader.impl.entrypoint.EntrypointUtils.invoke0(EntrypointUtils.java:47) ~[fabric-loader-0.14.19.jar:?]
	... 7 more

