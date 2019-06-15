```javascript
import React from 'react';
import logo from './logo.svg';
import './App.css';

// set the defaults
const LanguageContext = React.createContext({
  language: "en",
  setLanguage: () => {}
});

class LanguageSwitcher extends React.Component {
  render() {
    return (
      <LanguageContext.Consumer>
        {({ language, setLanguage }) => (
          <button onClick={() => setLanguage("jp")}>
            Switch Language (Current: {language})
          </button>
        )}
      </LanguageContext.Consumer>
    );
  }
}
class App extends React.Component {
  setLanguage = language => {
    this.setState({ language });
  };

  state = {
    language: "en",
    setLanguage: this.setLanguage
  };

  render() {
    return (
      <LanguageContext.Provider value={this.state}>
        <h2>Current Language: {this.state.language}</h2>
        <p>Click button to change to jp</p>
        <div>
          {/* Can be nested */}
          <LanguageSwitcher />
        </div>
      </LanguageContext.Provider>
    );
  }
}
export default App;
```

```javascript
import React from 'react';
import logo from './logo.svg';
import './App.css';

// set the defaults
const LanguageContext = React.createContext({
  language: "en",
});

const LanguageSwitcher = () => {
  return (
    <LanguageContext.Consumer>
      {({ state, setState }) => (
        <button onClick={() => {setState("jp")} }>
          Switch Language (Current: {state})
        </button>
      )}
    </LanguageContext.Consumer>
  );
}
const App = () => {
  const [state, setState] = React.useState("en");
  return (
    <LanguageContext.Provider value={ {state,setState} }>
      <h2>Current Language: {state}</h2>
      <p>Click button to change to jp</p>
      <div>
        {/* Can be nested */}
        <LanguageSwitcher />
      </div>
    </LanguageContext.Provider>
  );
}
export default App;
```