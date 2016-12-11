Lots of times we want to display some data and provide the user with an interface to edit this data.
It's very simple when the changes are persisted immediately.
What happens though when we want to be able to track the changes and/or provide option to cancel the changes altogether or actively submit them?
In this case we need to have such ability at the *View Model* layer of an *MVVM* application. 

Such functionality is provided by ```EditableObjectViewModel```.
This class exposes two commands: ```ApplyCommand``` and ```CancelChangesCommand``` which should be bound 
to the appropriate UI elements. Executing the commands will automatically save/cancel the changes inside
the underlying model. A sample usage would be:
```
//ViewModel
public sealed partial class EditableViewModel : EditableObjectViewModel<IEditableModel>
{
     protected override Task<bool> SaveMethod(IEditableModel model)
     {
          // put some custom model saving logic here...
          return true;
     }
}

//View
<Button Command="{Binding Path=ApplyCommand, Mode=OneTime}"/>
<Button Command="{Binding Path=CancelChangesCommand, Mode=OneTime}"/>
```

Overriding ```SaveMethod``` is mandatory as the base class provides no custom model saving logic.