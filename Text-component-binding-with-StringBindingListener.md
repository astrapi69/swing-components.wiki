Here is a small description how to bind the string content of a swing text component with StringBindingListener and the Model class. For instance if we have a PasswordPanel with username and pw we can bind the username textfield as follows:

```java


import static de.alpharogroup.model.typesafe.TypeSafeModel.from;
import static de.alpharogroup.model.typesafe.TypeSafeModel.model;

...

final NewPasswordPanel newPasswordPanel = new NewPasswordPanel();
// example of binding model with a textfield with the class StringBindingListener...
Model<String> usernameModel =  model(from(newPasswordPanel.getModel()).getUsername());
newPasswordPanel.getTxtUsername().getDocument()
     .addDocumentListener(new StringBindingListener(usernameModel));
```

Now the JTextField content is bind with the usernameModel that represent a PropertyModel.
