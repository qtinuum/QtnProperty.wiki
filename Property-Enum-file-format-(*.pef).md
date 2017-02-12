Defining property sets is a very similar with defining GUI elements. In most cases it's just hierarchy of objects with attributes. Now many GUI frameworks allow define GUI stuff using declarative language (like QML in Qt or XAML in .NET) in contrast of imperative C++ code.

So PEF format was introduced to help users to define properties in declarative way.

Let's consider the following example. Here is a simple property set with three sub properties.

```C++
    #include "Core/PropertyCore.h"
    ...
    auto textAttr = new QtnPropertySet(nullptr);
    textAttr.setName("TextAttributes");

    auto wrapping = new QtnPropertyBool(textAttr);
    wrapping->setName("WordWrap");
    wrapping->setDescription("Text word wrapping");
    wrapping->setValue(true);

    auto height = new QtnPropertyInt(textAttr);
    height->setName("Height");
    height->setDescription("Text height");
    height->setMaxValue(100);
    height->setMinValue(1);
    height->setStepValue(1);
    height->setValue(16);

    auto textColor = new QtnPropertyQColor(textAttr);
    textColor->setName("Color");
    textColor->setDescription("Foreground text color");
    textColor->setValue(QColor(0, 0, 0));
```

This code has a lot of redundancy and can be represented in more compact and elegant way using PEF ([TextAttribues.pef](https://github.com/lexxmark/QtnProperty/blob/master/Docs/Example/TextAttributes.pef)):

```C++
#include "Core/PropertyCore.h"

property_set TextAttributes
{
    Bool WordWrap
    {
        description = "Text word wrapping";
        value = true;
    }
    Int Height
    {
        description = "Text height";
        value = 16;
        minValue = 1;
        maxValue = 100;
        stepValue = 1;
    }
    QColor Color
    {
        description = "Foreground text color";
        value = QColor(0, 0, 0);
    }
}
```
QtnPEG (Property/Enum Generator) executable converts *.pef file info C++ code. For example
```C++
QtnPEG.exe TextAttrubutes.pef 
```
will produce [TextAttributes.pef.h](https://github.com/lexxmark/QtnProperty/blob/master/Docs/Example/TextAttributes.pef.h) and [TextAttributes.pef.cpp](https://github.com/lexxmark/QtnProperty/blob/master/Docs/Example/TextAttributes.pef.cpp) files where QtnPropertySetTextAttributes class is declared and implemented.


PEF files consist of several parts. Each part is optional.
#Includes
To include some file in the generated *.h or *.cpp file you can use three include directives:
```
#include "foo.h"
or
#include_h "foo.h"
```
will include "foo.h" file into generated *.h file.
```
#include_cpp "foo.h"
```
will include "foo.h" into generated *.cpp file

#C++ code
You can inject any C++ code into generated files using the following constructions:
```
code_h
{
    // this code goes into header file
    std::string foo();
}

code_cpp
{
    // this code goes into source file
    std::string foo()
    {
        return "Hello from foo"s;
    }
}
``` 

