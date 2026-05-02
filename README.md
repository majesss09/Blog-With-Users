# Blog With Users

A Flask-based blog application with user authentication, post creation, and commenting features, built using Flask, SQLAlchemy, Flask-Login, Flask-WTF, WTForms, Bootstrap-Flask, Flask-CKEditor, Flask-Gravatar, and Werkzeug.

## Features

- User registration and login
- Create and edit blog posts
- Comment on posts
- Gravatar integration
- CKEditor for rich text editing
- Bootstrap 5 styling

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/blog-with-users.git
   cd blog-with-users
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:
   Create a `.env` file in the root directory and add:
   ```
   SECRET_KEY=your_secret_key_here
   ```

5. Run the application:
   ```bash
   python main.py
   ```

6. Open your browser and go to `http://127.0.0.1:5000/`

## Technologies Used

- Flask
- SQLAlchemy
- Flask-Login
- Flask-WTF
- WTForms
- Bootstrap-Flask
- Flask-CKEditor
- Flask-Gravatar
- Werkzeug
- Flask-WTF
- Bootstrap 5
- CKEditor
- Gravatar

## License

This project is open source and available under the [MIT License](LICENSE).