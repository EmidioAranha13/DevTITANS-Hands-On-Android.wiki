# Objetivos
A tela de login deve ler os estados atuais de login e senha e mostrar uma mensagem de erro caso seja inserido o login/senha errado.

# Responsáveis
Responsável 1: Lahis Almeida

```
- Criou uma função no ViewModel que verifica as credenciais no momento que o botão "Enviar" é apertado;
- Exibiu um Toast com a mensagem "Login/Senha invalidos" caso as credenciais não estejam certas;
- Documentação.
```

Responsável 2 : Emídio Aranha
```
Chamou a função de navegação para a tela "List" caso as credenciais estejam certas
Mergiou brach `auth` com as alterações anteriores (branch `master`)
```

# Etapas de Desenvolvimento da Atividade

## Criação de função no ViewModel que verifica as credenciais de login

Para execução desta atividade, o arquivo da view ```PreferencesViewModel`` foi modificado para:

```

@HiltViewModel
class PreferencesViewModel @Inject constructor(
    handle: SavedStateHandle,
) : ViewModel() {
    // O estado da tela, incluindo as credenciais e o estado de erro/sucesso do login
    var preferencesState by mutableStateOf(PreferencesState(
        login = "devtitans", // Login pré-definido
        password = "123",    // Senha pré-definida
        preencher = true     // Se a opção de salvar está marcada ou não
    ))
        private set

    // Função para atualizar o login
    fun updateLogin(login: String) {
        preferencesState = preferencesState.copy(login = login)
    }

    // Função para atualizar a senha
    fun updatePassword(password: String) {
        preferencesState = preferencesState.copy(password = password)
    }

    // Função para atualizar a opção de salvar as credenciais
    fun updatePreencher(preencher: Boolean) {
        preferencesState = preferencesState.copy(preencher = preencher)
    }

    // Função que verifica as credenciais
    fun checkCredentials(login: String, password: String): Boolean {
        // To Debug login error
        Log.d("PreferencesViewModel", "Checking credentials: input login=$login, input password=$password")
        Log.d("PreferencesViewModel", "Stored credentials: login=${preferencesState.login}, password=${preferencesState.password}")


        return (login == preferencesState.login && password == preferencesState.password)
    }
}

Foram alimentadas as funções:
* `updateLogin`: atualiza o login por meio do preferencesState;
* `updatePassword`: atualiza o password por meio do preferencesState;
* `updatePreencher`: atualiza o salvamento das credenciais preenchidas;
* `checkCredentials`: função que verifica se as credenciais, retornando true caso estejam corretas e false, caso não estejam corretas.
```


## Exibição de feedback de crendenciais (Toast)

Uma vez finalizada a função de check de credenciais, o próximo passo é exibir um feedback de login bem sucedido ou inválido ao usuário. Desta forma, no arquivo ``Login.kt``, foi adicionando ao composable do `Login`, no trecho do evento de clicar no botão de `enviar`, uma chama de verificação e trigger de feedback, como pode ser visualizado no trecho do código a seguir:

```
(...)
 Button(
    onClick = {
       // Chama a função para verificar as credenciais
       if (viewModel.checkCredentials(login, password)) {
          // Login bem-sucedido
          Toast.makeText(context, "Login bem-sucedido!", Toast.LENGTH_SHORT).show()
          // Aqui você pode navegar para outra tela
          // navController.navigate("list_screen")  // Aqui a navegação para a tela List
       } else {
          // Exibe mensagem de erro
          Toast.makeText(context, "Login/Senha inválidos", Toast.LENGTH_SHORT).show()
       }
    }
(...)
```

Logo, após feita a verificação de credenciais, o respectivo Toast é exibido. Ao final, desta atividade. O check de autenticação com feedback ficou funcional, como pode ser visto nas figuras a seguir:

<img src="https://github.com/user-attachments/assets/e261592b-0e84-40f7-8f6b-db12688ca28d" alt="OK." align="center" width=300 /> 
<img src="https://github.com/user-attachments/assets/d285e0ce-8081-41c5-8dde-b5875ae503ed" alt="NOT OK." align="center" width=300 /> 




## Chamar a função de navegação para a tela "List" 

Ao final desta atividade, as alterações da branch ``auth`` foram sincronizadas com a branch ``master``

# Dificuldades Encontradas
* [Lahis] Tive bastante dificuldade em configurar em buildar o projeto no Android Studio no meu PC pessoal (Windows), mesmo ajustando os arquivos de configuração. Acabei desenvolvendo a tarefa no notebook do laboratório mesmo (Linux);
* [Lahis] No computador do laboratório, tive alguns problemas com o Android Studio:
  * Android Studio não pegava ctr+c/crtl+v. Resolvi isso reiniciando-o a IDE;
  * Emulador bloqueva os campos de login e senha. Resolvemos isso conectando um dispositivo real.