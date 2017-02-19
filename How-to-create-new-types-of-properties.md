You can look at any particular property implementation to learn how to create new properties. For example see [PropertyBool.h](https://github.com/lexxmark/QtnProperty/blob/master/Core/Core/PropertyBool.h) and [PropertyBool.cpp](https://github.com/lexxmark/QtnProperty/blob/master/Core/Core/PropertyBool.cpp).   
***
Here I will briefly describe minimal requirements and helpful classes for new property classes.
***   
Any property class must be derived from [QtnProperty](https://github.com/lexxmark/QtnProperty/blob/master/Core/Property.h) class. Usually I make three classes for one type (_bool_ in case of boolean properties), see PropertyBool.h file mentioned above.    
The first class _QtnPropertyBool_ stores _bool_ value by itself, the second one _QtnPropertyBoolCallback_ uses callbacks to retrieve and store _bool_ value. And finally _QtnPropertyBoolBase_ as base class for two previous classes. You are free to develop only one class _QtnPropertyFoo_ that stores value of _Foo_ type if you are not going to use callback properties.   
   
If you are developing property that holds single value, you can use [QtnSinglePropertyBase<T>](https://github.com/lexxmark/QtnProperty/blob/master/Core/Auxiliary/PropertyTemplates.h#L26) helper class as a base class. _QtnSinglePropertyBase<T>_ implements _value_/_setValue_ functions and some other useful stuff. You only have to override it's _valueImpl_ and _setValueImpl_ abstract functions to decide where and how retrieve or store property value. For example see implementation of the _QtnPropertyBoolBase_ class:
```
class QTN_PE_CORE_EXPORT QtnPropertyBoolBase: public QtnSinglePropertyBase<bool>
{
    Q_OBJECT
    QtnPropertyBoolBase(const QtnPropertyBoolBase& other) Q_DECL_EQ_DELETE;

public:
    explicit QtnPropertyBoolBase(QObject *parent)
        : QtnSinglePropertyBase<bool>(parent)
    {
    }

protected:
    // string conversion implementation
    bool fromStrImpl(const QString& str) override;
    bool toStrImpl(QString& str) const override;

    P_PROPERTY_DECL_MEMBER_OPERATORS(QtnPropertyBoolBase)
};

P_PROPERTY_DECL_ALL_OPERATORS(QtnPropertyBoolBase, bool)
```
    
Another useful class is [QtnSinglePropertyValue](https://github.com/lexxmark/QtnProperty/blob/master/Core/Auxiliary/PropertyTemplates.h#L130). It used to 