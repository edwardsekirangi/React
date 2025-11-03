# 📁 PROJECT EXPORT FOR LLMs

## 📊 Project Information

- **Project Name**: `React`
- **Generated On**: 2025-11-03 07:21:10 (Africa/Nairobi / GMT+03:00)
- **Total Files Processed**: 1
- **Export Tool**: Easy Whole Project to Single Text File for LLMs v1.1.0
- **Tool Author**: Jota / José Guilherme Pandolfi

### ⚙️ Export Configuration

| Setting | Value |
|---------|-------|
| Language | `en` |
| Max File Size | `1 MB` |
| Include Hidden Files | `false` |
| Output Format | `both` |

## 🌳 Project Structure

```
└── 📄 index.html (1.43 KB)
```

## 📑 Table of Contents

**Project Files:**

- [📄 index.html](#📄-index-html)

---

## 📈 Project Statistics

| Metric | Count |
|--------|-------|
| Total Files | 1 |
| Total Directories | 0 |
| Text Files | 1 |
| Binary Files | 0 |
| Total Size | 1.43 KB |

### 📄 File Types Distribution

| Extension | Count |
|-----------|-------|
| `.html` | 1 |

## 💻 File Code Contents

### <a id="📄-index-html"></a>📄 `index.html`

**File Info:**
- **Size**: 1.43 KB
- **Extension**: `.html`
- **Language**: `html`
- **Location**: `index.html`
- **Relative Path**: `root`
- **Created**: 2025-11-03 07:12:42 (Africa/Nairobi / GMT+03:00)
- **Modified**: 2025-11-03 07:08:02 (Africa/Nairobi / GMT+03:00)
- **MD5**: `cb1456db8efb9cc7002819d2284e9daa`
- **SHA256**: `9cd61985c391e5f5995bc3beb1e5c873b2991169bee17ff84175314c34197146`
- **Encoding**: ASCII

**File code content:**

```html
<html>
  <body>
    <div id="app"></div>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <script type="text/jsx">
      const app = document.getElementById('app');
     

    

    function createTitle(title){
        if (title){
            return `Cool ${title}`;
        }
        else {
            return 'No Title';
        }
    }

     function Header({ title }) {
        return <h1>{createTitle(title)}</h1>;
    }

    function handleClick(){
      console.log("increment like count");
      setLikes(likes + 1);
    }

      function HomePage() {

        const names = ['Alice', 'Bob', 'Charlie'];
        const [likes, setLikes] = React.useState(0);
        return (
          <div>
            <Header title="React" />
            <Header title="A new title" />
            <Header title="It's Batman" />
            <ul>
                {names.map((name) => (
                  <li>{name}</li>
                ))}
            </ul>
            <p>Welcome to our website!</p>

            <button onClick={handleClick}>Like({likes})</button>
          </div>
        );
      }

      const root = ReactDOM.createRoot(app);
      root.render(<HomePage />);
    </script>
  </body>
</html>

```

---

