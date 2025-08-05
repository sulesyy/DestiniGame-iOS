Destini is a fully customized interactive storytelling app developed in Swift with UIKit. This project demonstrates a clean and scalable architecture using the Model-View-Controller (MVC) design pattern and features a completely redesigned user interface built from scratch.

Features

- Complete Custom UI: 
  Created with completely personal design and coding.
  
- Scalable MVC Architecture:  
  The story logic and progression are encapsulated in the `StoryBrain` model, which manages the current state and transitions based on user choices, separating business logic from UI code in the `ViewController`.

- Dynamic Story Management:
  Story segments are represented by the `Story` struct, including text content and choice destinations, enabling easy extension of the storyline without cluttering the controller.

- User Interaction: 
  Users select between two choices per story segment, which updates the story dynamically and allows for multiple endings.

Technologies Used

- Swift 5  
- UIKit framework  
- MVC design pattern for code organization  
- Xcode 11 or later  
- Compatible with iOS 13+

Project Structure

- Model:
  - `Story.swift` — Defines the data structure for story segments, including story text and choice destinations.  
  - `StoryBrain.swift` — Contains the story logic and manages progression based on user selections.

- Controller: 
  - `ViewController.swift` — Handles UI updates and user interactions, connects to the `StoryBrain` for story data.

- View:  
  - Story label and choice buttons fully customized via code and storyboard.  
  - Launch screen designed from scratch to match the app theme.  
  - Custom assets and icons created or selected to enhance the user experience.
<img width="429" height="946" alt="Ekran Resmi 2025-08-05 18 43 19" src="https://github.com/user-attachments/assets/8a3e0cfc-699d-491c-98c0-30cf5d0d83f4" />
<img width="429" height="946" alt="Ekran Resmi 2025-08-05 18 41 06" src="https://github.com/user-attachments/assets/35ffdaa9-9985-429a-9745-a739aa122119" />
<img width="429" height="946" alt="Ekran Resmi 2025-08-05 18 40 52" src="https://github.com/user-attachments/assets/ef273ccc-6d81-4517-a414-7b1ceb440e8d" />




