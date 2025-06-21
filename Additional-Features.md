# Additional Features
The EduBlocks-Flutter app has 5 additional features used for the research project:
- [Code/Syntax Colour Matching](https://github.com/IainSimpsonCode/EduBlocks-Flutter-Docs/wiki/Additional-Features#codesyntax-colour-matching)
- More Detailed Error Messages
- Highlight Blocks Causing Errors (Greyscale)
- Highlight Blocks Causing Errors (Red Outline)
- Line Numbering

There are a further 2 additional features that are used to facilitate the research, however are not measured by, nor are the focus of, the research:
- Login Screen: Users are prompted to login to the app using a 4 digit ID number. This allows the researcher to track the progress of individual users across multiple tasks.
- Production Mode: When production mode is enabled, the app is presented in the view for the end-user. When disabled, the app has a number of developer-only features, such as a grid on-screen to help align blocks and measure their positions.

## Toggling Features
Each feature can be toggled via a series of variables:
![image](https://github.com/user-attachments/assets/d9a8ab36-4802-4670-9fb7-67fa4fd69c65)

## Code/Syntax Colour Matching
When enabled, the code displayed on the ```codeTextPanel()``` will be displayed in colours matching the colours of the blocks they relate to. For example, ```print``` will display as orange, to match the orange blocks, instead of the standard blue colour it would appear in. Additionally, variable names would display blue, in accordance with the colour of variable blocks, as opposed to the standard red.
![image](https://github.com/user-attachments/assets/f92427dc-1520-4de9-b0f5-8a04877e5f82)

## More Detailed Error Messages
When enabled, error messages sent by the compiler will be shown in a more detailed, and more human readable fashion. In practice, these more readable error messages could be created dynamically, or a bank of readable messages could be produced for each error type and scenario. In this prototype, only 5 of these error messages will be created (1 per task), and these readable error messages will only appear when the user reaches a designated place in the task. If the user attempts to run the code, or reaches an unexpected error, earlier in the task, then the standard output will be shown.
![image](https://github.com/user-attachments/assets/2d0d89e4-dc42-4bde-a95a-34b942e919ad)

