Welcome to the JustAWrench wiki!

## Getting Started
To get started, use CurseMaven to import this mod into your workspace.

```
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
```

```
dependencies {
    implementation "curse.maven:justawrench-827709:<fileid>"
}
```

### API
The mod has a very simple API, just use the `WrenchFunctions#register` function to register your block's class and the function to determine the block state that should be placed. The next step is to add your block/tag to the "justawrench:wrenchables" block tag, located at `data/justawrench/tags/blocks/wrenchables`.

And you're done! Feel free to let me know if you've added compat and I'll add it to the curseforge page. Thanks for reading!