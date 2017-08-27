## Comments
In general, heavy use of comments should be avoided as may clutter the code if describing something obvious, or may indicate that the code is being written in a way that it is not self explanatory or methods are too long. Generally the names of the methods being called should clearly explain what is happening.

If something a little unusual is happening that requires explanation to most developers, a sparingly used comment is acceptable. Method or class level comments that explain the purpose of the method or class are also okay, for example
```
// Displays a list of participants to the user and allows
//them to select one.
export class ParticipantsComponent {
```

## Capitalisation - Front-end
Class names should be in PascalCase
```
export class ParticipantsComponent {
```
not
```
export class participantsComponent {
```

but file names should be in camelCase, for example `participants.component.ts`.

Method names and variables (including parameters) should be in camelCase: `ngOnInit(){` not `NgOnInit(){`

`participants: Array<Participant> = [];` not `Participants: Array<Participant> = [];`

## Capitalisation - Back-end
Class names should be in PascalCase
```
public class EnterpriseController {
```
not
```
public class EnterpriseController {
```
and file names should be the same as the class name, with the appropriate extension, for example `EnterpriseController.cs`.

Method names and all variables except for private member variables should be in camelCase. Private member variables should begin with an underscore, followed by a camelCase name.
```
private string _firstName
```

## Braces - Front-end
The opening braces for classes, methods, and other blocks should be on the same line as the identifier. This is [recommended JavaScript practice](https://stackoverflow.com/a/3218860/5740181).
```
ngOnInit(){
  this.refresh();
}
```
and not
```
ngOnInit()
{
  this.refresh();
}
```

## Braces - Back-end
The opening braces for classes, methods, and other blocks should be on a line of their own after the identifier. This is relatively standard for C# code, and is done automatically by Visual Studio when writing C# code.
```
public EnterpriseController()
{

}
```
and not
```
public EnterpriseController(){
  
}
```