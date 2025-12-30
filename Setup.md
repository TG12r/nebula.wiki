# Setting Up Nebula For Users

You only need to download the app from the last release on the 
[releases page](https://github.com/TG12r/nebula/releases).

# Setting Up Nebula For Devs

Ready to dive in? Awesome. Here is how you get **Nebula** running on your local machine.

## Prerequisites
Before we start, make sure you have:
1.  **Flutter SDK** (Version 3.10 or higher).
2.  A **Supabase** Project (Free tier is perfect).

## Quick Start

### 1. Clone the Repo
Get the code on your machine:
```
git clone https://github.com/TG12r/nebula.git
cd nebula
```

### 2. Environment Variables
Nebula needs to talk to the stars (Supabase). Create a `.env` file in the root of the project:

```
SUPABASE_URL=your_project_url_here
SUPABASE_ANON_KEY=your_anon_key_here
```
*You can find these keys in your Supabase Dashboard > Project Settings > API.*

### 3. Generate Code
Since we use `envied` for secure API keys, you need to generate the config files:
```bash
dart run build_runner build -d
```

### 4. Run it!
Install dependencies and launch:
```
flutter pub get
flutter run
```

---
**Need help?** Open an issue in the repo!
