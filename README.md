# SVG Font Awesome

A collection of all [Font Awesome](https://fontawesome.com) Free SVG icon paths as Java enum constants -- ready to be
used in any Java program.

| Light                                                                                              | Dark                                                                                             |
|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| ![FontAwesome light](https://github.com/Maran-Tools/svgnode/blob/demo/docs/fontawesome-light.webp) | ![FontAwesome dark](https://github.com/Maran-Tools/svgnode/blob/demo/docs/fontawesome-dark.webp) |

## Features

- 🎨 All Font Awesome Free icons as Java enums: Solid, Regular, and Brand
- 🔗 No dependencies except the tiny [SVG](https://github.com/Maran-Tools/svg) interface
- 📐 Designed as a companion library for [SvgNode](https://github.com/Maran-Tools/svgnode) for use in JavaFX applications -- but works in any Java context

## Installation

### Requirements

| Dependency | Version |
|------------|---------|
| Java       | 25+     |

### Maven

```xml
<dependency>
    <groupId>tools.maran</groupId>
    <artifactId>svg-fontawesome</artifactId>
    <version>1.1.1</version>
</dependency>
```

### Gradle

```groovy
implementation 'tools.maran:svg-fontawesome:1.1.1'
```

## Usage

### Pure Java

```java
import tools.maran.svg.fontawesome.FASolid;

String path = FASolid.HOME.path();
```

#### With the SVG type

```java
import tools.maran.svg.SVG;
import tools.maran.svg.fontawesome.FARegular;
import tools.maran.svg.fontawesome.FASolid;

SVG svg = FASolid.HOME;
// Switch from solid to regular SVG.
svg = FARegular.HOME;
```

### Usage with [SvgNode](https://github.com/Maran-Tools/svgnode)

#### Java

```java
import tools.maran.svgnode.SvgNode;
import tools.maran.svg.fontawesome.FASolid;

SvgNode node = new SvgNode(FASolid.HOME.path(), 32);
```

#### FXML

```xml
<?import tools.maran.svgnode.SvgNode?>
<?import tools.maran.svg.fontawesome.FASolid?>

<SvgNode size="32" color="RED">
    <path>
        <FASolid fx:constant="HOME"/>
    </path>
</SvgNode>
```

## Changelog

### Version 1.1.1

- Initialize the icons at build time in GraalVM native images, for a smaller binary and faster startup
- Improve documentation
- Update dependencies

### Version 1.1.0

- Update Font Awesome Free from 7.2.0 to 7.3.1

### Version 1.0.0

- Initial release (Font Awesome Free 7.2.0)

## Acknowledgements

This project includes SVG icon data from [Font Awesome](https://fontawesome.com),
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

See also: [Font Awesome License](https://fontawesome.com/license/free)
