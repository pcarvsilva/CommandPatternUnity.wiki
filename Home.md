# Installing

Insert it into your Unity project's assets folder

# Using

Insert a Command subscriber and insert subscriptions with your custom Commands
Insert a Command Controller somewhere on a scene's game object

Subscribe the agent via
```
CommandController.instance.SelectAgent(GameObject agent);
```

# Custom Commands

Create a script just like

```
public class ExampleClass : MonoBehaviour, ICommand {
     private GameObject target;
     void OnClick(GameObject agent,Raycasthit hit) {
         //Some code
     }
}
```