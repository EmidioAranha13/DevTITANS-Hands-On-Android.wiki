### Responsável 1: Emídio Aranha

# Tela de Preferencias 

### Objetivo

Definir as classes e funções para salvar os dados das preferencias

### Feito

## Atividade 3.1


```
# Classe
data class PreferencesState(
    var login: String = "",
    var password: String = "",
    var preencher: Boolean = false, // Para salvar ou não as credenciais
    var isLoggedIn: Boolean = false, // Estado de login (se o login foi bem-sucedido)
    var errorMessage: String? = null // Mensagem de erro (caso as credenciais sejam inválidas)
)

#funções

@HiltViewModel
class PreferencesViewModel @Inject constructor() : ViewModel() {
    // O estado da tela, incluindo as credenciais e o estado de erro/sucesso do login
    var preferencesState by mutableStateOf(PreferencesState())
        private set

    // Função para atualizar o login
    fun onLoginChanged(login: String) {
        preferencesState = preferencesState.copy(login = login)
    }

    // Função para atualizar a senha
    fun onPasswordChanged(password: String) {
        preferencesState = preferencesState.copy(password = password)
    }

    // Função para atualizar a opção de salvar as credenciais
    fun onPreencherChange(preencher: Boolean) {
        preferencesState = preferencesState.copy(preencher = preencher)
    }

    fun onIsLoggedInChanged(isLoggedIn: Boolean) {
        preferencesState = preferencesState.copy(isLoggedIn = isLoggedIn)
    }

    fun errorMessage(errorMessage: String?) {
        preferencesState = preferencesState.copy(errorMessage = errorMessage)
    }
}
```



### Responsáve 2: Lahis Almeida

Adicionais necessários para as atividades seguintes (Adicionar)