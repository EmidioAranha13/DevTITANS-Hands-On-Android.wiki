# Objetivos
A tela de login deve ler os estados atuais de login e senha e mostrar uma mensagem de erro caso seja inserido o login/senha errado.

# Responsáveis
Responsável 1: Lahis Almeida

```
- Criou uma função no ViewModel que verifica as credenciais no momento que o botão "Enviar" é apertado
- Exibiu um Toast com a mensagem "Login/Senha invalidos" caso as credenciais não estejam certas.
```

Responsável 2 : Emídio Aranha
```
Chamou a função de navegação para a tela "List" caso as credenciais estejam certas
Mergiou brach `auth` com as alterações anteriores (branch `master`)
```

# Etapas de Desenvolvimento da Atividade

## Criação de função no ViewModel que verifica as credenciais de login:


## Exibição de feedback de crendenciais (Toast)

Ao final, desta atividade. O check de autenticação com feedback ficou funcional, como pode ser visto nas figuras a seguir:

<img src="https://github.com/user-attachments/assets/e261592b-0e84-40f7-8f6b-db12688ca28d" alt="OK." align="center" width=300 /> 
<img src="https://github.com/user-attachments/assets/d285e0ce-8081-41c5-8dde-b5875ae503ed" alt="NOT OK." align="center" width=300 /> 




## Chamar a função de navegação para a tela "List" 

Ao final desta atividade, as alterações da branch ``auth`` foram sincronizadas com a branch ``master``

# Dificuldades Encontradas
* [Lahis] Tive bastante dificuldade em configurar em buildar o projeto no Android Studio no meu PC pessoal (Windows), mesmo ajustando os arquivos de configuração. Acabei desenvolvendo a tarefa no notebook do laboratório mesmo (Linux);
* [Lahis] No computador do laboratório, tive alguns problemas com o Android Studio:
  * Android Studio não pegava ctr+c/crtl+v. Resolvi isso reiniciando-o a IDE;
  * Emulador bloqueva os campos de login e senha. Resolvemos isso conectando um dispositivo real.