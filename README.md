# 📝 To-Do List App (React Native)

Um aplicativo simples de lista de tarefas desenvolvido em **React Native** utilizando **Expo**.
O objetivo é permitir ao usuário adicionar, visualizar e remover tarefas do dia de forma prática e intuitiva.

---

## 🚀 Tecnologias utilizadas

* [React Native](https://reactnative.dev/)
* [Expo](https://expo.dev/)
* JavaScript (ES6+)
* Hooks do React (`useState`)
* Componentes nativos: `View`, `Text`, `TextInput`, `TouchableOpacity`, `KeyboardAvoidingView`, `Platform`

---

## 📱 Funcionalidades

✅ Adicionar novas tarefas
✅ Listar todas as tarefas criadas
✅ Remover tarefas ao tocar nelas
✅ Interface simples e responsiva
✅ Oculta o teclado automaticamente após adicionar uma tarefa

---

---

## ⚙️ Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/seu-usuario/to-do-list-app.git
cd to-do-list-app
```

### 2. Instalar dependências

```bash
npm install
# ou
yarn install
```

### 3. Iniciar o servidor Expo

```bash
npx expo start
```

### 4. Rodar no celular ou emulador

* Escaneie o QR Code com o app **Expo Go** (Android/iOS)
* Ou pressione `a` (Android) / `i` (iOS) no terminal para abrir no emulador

---

## 🧠 Lógica principal

* O hook `useState` controla o estado da tarefa digitada e da lista de tarefas:

  ```js
  const [task, setTask] = useState();
  const [taskItems, setTaskItems] = useState([]);
  ```

* A função `handleAddTask()` adiciona uma nova tarefa à lista:

  ```js
  const handleAddTask = () => {
    Keyboard.dismiss();
    setTaskItems([...taskItems, task]);
    setTask(null);
  }
  ```

* A função `completeTask(index)` remove uma tarefa pelo índice:

  ```js
  const completeTask = (index) => {
    let itemsCopy = [...taskItems];
    itemsCopy.splice(index, 1);
    setTaskItems(itemsCopy);
  }
  ```

---

## 🎨 Layout

* Interface minimalista com design limpo e cores suaves;
* Cada tarefa é representada por um componente `Task`, que exibe:

  * Um quadrado colorido à esquerda;
  * O texto da tarefa;
  * Um pequeno círculo decorativo à direita.

---