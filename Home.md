Welcome to the DevTITANS-Hands-On-Android wiki!

# Equipe 4

> Team
> - Roger Mateus França da Silva 
> - Dayvson dos Santos Silva - @userddsilva
> - Natanael Bezerra de Oliveira
> - MARCOS ANDRE ARAUJO COSTA
> - Tiago Dos Santos de Souza
> - Adriano Brandão Mourão

## #2 Login Screen Composable (Adriano e Tiago)

* 2.1 [Login Screen Composable](https://github.com/NBO2001/DevTITANS-Hands-On-Android/pull/4)
<img width="372" height="850" alt="image" src="https://github.com/user-attachments/assets/ffff7e41-45ac-4700-a73d-935bbd7d5f5d" />

* 2.2 [feat: Add LoginViewModel skeleton](https://github.com/NBO2001/DevTITANS-Hands-On-Android/pull/3)

<img width="889" height="576" alt="image" src="https://github.com/user-attachments/assets/23e083ef-ee69-4a34-8f09-5cdf55633c15" />


## [#3 - Preferencias ViewModel - Natanael ](https://github.com/NBO2001/DevTITANS-Hands-On-Android/pull/25)

<img width="322" height="683" alt="image" src="https://github.com/user-attachments/assets/22bd4479-33d8-4538-8a74-67dc5680bf8e" />

<img width="318" height="671" alt="image" src="https://github.com/user-attachments/assets/721e65e5-e765-46fd-8cca-97a1382aff2c" />

<img width="310" height="677" alt="image" src="https://github.com/user-attachments/assets/c239de04-34f8-4b83-9015-084e2659bd36" />


## [#4 - Autenticação - Adriano](https://github.com/NBO2001/DevTITANS-Hands-On-Android/pull/4)

<img width="311" height="648" alt="image" src="https://github.com/user-attachments/assets/ea62a120-4108-4295-95ad-5ea26f36b5af" />

<img width="309" height="681" alt="image" src="https://github.com/user-attachments/assets/aeba5d07-2347-4e3b-b2de-5ee35c220448" />



## [#5 - List Composable - Dayvson](https://github.com/NBO2001/DevTITANS-Hands-On-Android/issues/8)

<img width="889" height="576" alt="image" src="https://github.com/user-attachments/assets/d6b49bd4-4ebd-4ccc-899e-43b3a6beb7bc" />


<img width="300" height="700" alt="image" src="https://github.com/user-attachments/assets/792d37a3-5912-4209-b2ad-9edd593e6dc5" />

## [#6 -Banco de dados das Senhas - Dayvson](https://github.com/NBO2001/DevTITANS-Hands-On-Android/issues/6)

Implementação do banco de dados para a aplicação.

- PR: [#7](https://github.com/NBO2001/DevTITANS-Hands-On-Android/pull/7)

### Add required dependencies in DataDiModule for Hilt

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DataDiModule {
    @Provides
    @Singleton
    fun provideAppDatabase(@ApplicationContext appContext: Context): PlainTextDatabase {
        return Room.databaseBuilder(
            appContext,
            PlainTextDatabase::class.java,
            "plaint_text_database"
        ).build()
    }

    @Provides
    fun providePasswordDao(plainTextDatabase: PlainTextDatabase): PasswordDao {
        return plainTextDatabase.passwordDao()
    }

    @Provides
    @Singleton
    fun providePasswordDBStore(
        passwordDao: PasswordDao
    ): PasswordDBStore = LocalPasswordDBStore(passwordDao)

    @Provides
    @Singleton
    fun provideDBSimulator(): SimulatorDatabase = SimulatorDatabase()
}
```

### Split Simulator in another file

```kotlin
class SimulatorDatabase() {
    private val datalist = mutableListOf<String>();

    init {
        for (i in 1..100) {
            datalist.add("devtitans #$i");
        }

    }

    fun getData(): Flow<List<String>> = flow {
        delay(5000)
        emit(datalist)
    }
```

### Implement Dao methods
```kotlin

/**
 * Interface que define as operações de acesso ao banco de dados para gerenciamento de senhas.
 */
interface PasswordDBStore {

    /**
     * Obtém uma lista de todas as senhas armazenadas no banco de dados.
     *
     * @return Um [Flow] contendo uma lista de objetos [Password].
     */
    fun getList(): Flow<List<Password>>

    /**
     * Adiciona uma nova senha ao banco de dados.
     *
     * @param password O objeto [Password] a ser inserido.
     * @return O ID da senha inserida, representado como um [Long].
     */
    suspend fun add(password: Password): Long

    /**
     * Atualiza uma senha existente no banco de dados.
     *
     * @param password O objeto [Password] com os dados atualizados.
     */
    suspend fun update(password: Password)

    /**
     * Recupera uma senha do banco de dados pelo seu ID.
     *
     * @param id O ID da senha a ser recuperada.
     * @return O objeto [Password] correspondente ao ID, ou null se não encontrado.
     */
    fun get(id: Int): Password?

    /**
     * Salva uma senha no banco de dados, convertendo um objeto [PasswordInfo] em [Password].
     *
     * @param passwordInfo O objeto [PasswordInfo] contendo os dados da senha a ser salva.
     */
    suspend fun save(passwordInfo: PasswordInfo)

    /**
     * Verifica se o banco de dados de senhas está vazio.
     *
     * @return Um [Flow] emitindo [true] se o banco de dados estiver vazio, [false] caso contrário.
     */
    suspend fun isEmpty(): Flow<Boolean>
}

class LocalPasswordDBStore(
    private val passwordDao: PasswordDao
) : PasswordDBStore {
    override fun getList(): Flow<List<Password>> {
        return passwordDao.getAllPasswords()
    }

    override suspend fun add(password: Password): Long {
        return passwordDao.insert(password)
    }

    override suspend fun update(password: Password) {
        return passwordDao.update(password)
    }

    override fun get(id: Int): Password? {
        return passwordDao.get(id)
    }

    override suspend fun save(passwordInfo: PasswordInfo) {
        passwordDao.insert(passwordInfo.toPassword())
    }

    override suspend fun isEmpty(): Flow<Boolean> {
        return passwordDao.getAllPasswords().map { it.isEmpty() }
    }
}
```

### Update Hello Screen to show database data
````kotlin
@HiltViewModel
class ListViewModel @Inject constructor(
    private val passwordDBStore: PasswordDBStore
) : ViewModel() {
    var listState by mutableStateOf(ListViewState())
        private set
    private var dataList = mutableListOf<PasswordInfo>()

    init {
        viewModelScope.launch {
            if (passwordDBStore.isEmpty().stateIn(viewModelScope).value) {
                for (i in 1..100) {
                    val p = PasswordInfo(
                        i,
                        "devtitans #$i",
                        "devtitans #$i",
                        "devtitans #$i",
                        "devtitans #$i"
                    )
                    Log.d("ListViewModel", "Password: $p")
                    passwordDBStore.add(p.toPassword())
                }
            }
            dataList = passwordDBStore.getList().map { list ->
                list.map { it.toPasswordInfo() }
            }.stateIn(viewModelScope).value as MutableList<PasswordInfo>

            dataList.forEach {
                Log.d("ListViewModel", "Checking Password: $it")
            }

            collectData()
        }
    }

    fun collectData() {
        viewModelScope.launch {
            Log.d("ListViewModel", "Collecting data")
            delay(5000)
            listState = ListViewState(dataList, dataList.size)
            listState.listState.forEach {
                Log.d("ListViewModel", "ListState Password: $it")
            }
        }
    }
}
````

### List database items

<img width="400" height="900" alt="image" src="https://github.com/user-attachments/assets/d3cd16fc-703a-46b7-99a3-d688540e9b30" />


## [#7.1 - EditList Navegação](https://github.com/NBO2001/DevTITANS-Hands-On-Android/issues/15)

- PR: [#16](https://github.com/NBO2001/DevTITANS-Hands-On-Android/pull/16)

O código fornecido implementa uma tela de edição/adição de senhas (Edit_screen) no aplicativo Android, utilizando Jetpack Compose e Hilt para injeção de dependências. Abaixo está a análise detalhada do código, com foco na funcionalidade, estrutura e relação com a issue #5.

## Estrutura do Código
### 1. Data Class: EditListState

```kotlin
data class EditListState(
    val nameState: String = "",
    val usernameState: String = "",
    val passwordState: String = "",
    val notesState: String = ""
)
```

Propósito: Armazena o estado dos campos de entrada (nome, usuário, senha e notas) para a tela de edição.
Uso: Inicializa os campos com valores passados via argumentos (args.password) ou valores padrão vazios.
Observação: A classe é simples e eficaz para gerenciar o estado local, mas depende de args.password para preencher os dados iniciais.

### 2. Composable: Edit_screen
```kotlin
@Composable
fun Edit_screen(
    args: Screen.EditList,
    appState: PlainTextAppState,
    viewModel: EditPasswordViewModel = hiltViewModel()
)
```

### Parâmetros:

- args: Screen.EditList: Contém informações da senha a ser editada (ou nova senha, se id <= 0).
appState: PlainTextAppState: Gerencia a navegação do aplicativo (ex.: voltar com appState.back()).
viewModel: EditPasswordViewModel: ViewModel para salvar os dados no banco de dados, injetado via Hilt.


### Funcionalidade:

Usa Scaffold para estruturar a tela com uma barra superior (TopBarComponent) e um corpo com campos de entrada.
Inicializa o estado com EditListState baseado nos argumentos fornecidos.
Renderiza quatro campos de entrada (EditInput) para nome, usuário, senha e notas.
Inclui um botão para salvar as alterações, que cria um objeto PasswordInfo e o passa para o ViewModel.


### Observações:

A lógica de salvar (viewModel.savePassword) e voltar (appState.back) é acionada ao clicar no botão "Save".
A diferenciação entre "Add Password" e "Edit Password" é feita com base em args.password.id > 0.



### 3. Composable: EditInput
```kotlin
@Composable
fun EditInput(
    label: String,
    value: String,
    onValueChange: (String) -> Unit,
    inputHeight: Int = 60
)
```

Propósito: Componente reutilizável para campos de texto (usando OutlinedTextField).
Parâmetros:

label: Rótulo do campo (ex.: "Name", "Password").
value: Valor atual do campo.
onValueChange: Callback para atualizar o valor.
inputHeight: Altura personalizável do campo (padrão: 60dp, 120dp para notas).


Observação: Simples e eficiente, mas carece de validação de entrada (ex.: senha forte) ou opções de segurança (ex.: ocultar senha).

### 4. Composable: TopBarComponent
```kotlin
@Composable
fun TopBarComponent(
    title: String,
    showBackButton: Boolean = false,
    onBackClick: () -> Unit = {}
)
```
> Propósito: Renderiza a barra superior com título e botão de voltar (se aplicável).
Funcionalidade:

Usa TopAppBar do Material3 para exibir o título centralizado.
Mostra um ícone de voltar (ArrowBack) se showBackButton for verdadeiro.


> Observação: O uso de Icons.AutoMirrored.Filled.ArrowBack é adequado para suportar layouts RTL (right-to-left).

### Relação com a Issue #5
Embora a issue #5 mencione a criação de uma lista de senhas com LazyColumn e ListItem, o código fornecido foca na tela de edição/adição de senhas, que é complementar à funcionalidade da lista. Provavelmente, a tela de edição é acionada ao clicar em um item da lista ou no botão flutuante (+) da tela principal. As conexões são:

Integração com Banco de Dados: O EditPasswordViewModel sugere interação com o banco de dados (ex.: Room) para salvar senhas, alinhado com a recuperação de dados mencionada na issue.
Navegação: O uso de appState.back() indica integração com a navegação do aplicativo, possivelmente voltando para a lista após salvar.
UI Consistente: A captura de tela da issue mostra uma interface com tema escuro e botão flutuante, sugerindo que o código da tela de edição segue o mesmo padrão de design.

### Pontos Positivos

Boas Práticas do Compose: Uso de Scaffold, estados reativos (remember, mutableStateOf), e componentes reutilizáveis (EditInput, TopBarComponent).
Injeção de Dependências: Uso de Hilt para o ViewModel, facilitando testes e manutenção.
Navegação: Integração com PlainTextAppState para gerenciar fluxos de navegação.
Design Responsivo: Campos ocupam a largura total (fillMaxWidth) e têm espaçamento consistente (padding, spacedBy).

## Possíveis Melhorias

### Segurança de Senhas:

Adicionar opção para ocultar/mostrar a senha no campo EditInput (ex.: usando visualTransformation para mascarar).
Implementar validação de força de senha antes de salvar.

### Validação de Entrada:

Verificar campos obrigatórios (ex.: name e password) antes de salvar.
Exibir mensagens de erro para entradas inválidas.

### Feedback ao Usuário:

Adicionar um indicador de carregamento ou toast para confirmar que a senha foi salva.


### Acessibilidade:

Incluir contentDescription em todos os elementos interativos para suporte a leitores de tela.
Ajustar tamanhos de fonte e contraste para melhor legibilidade.


### Integração com a Lista:

O código da lista mencionada na issue (com LazyColumn e ListItem) não foi fornecido. Seria útil verificar como a tela de edição se conecta à lista.


### Exemplo de Melhoria (Ocultar Senha)
Para adicionar a funcionalidade de ocultar/mostrar a senha no EditInput:
```kotlin
@Composable
fun EditInput(
    label: String,
    value: String,
    onValueChange: (String) -> Unit,
    inputHeight: Int = 60,
    isPassword: Boolean = false
) {
    var passwordVisible by remember { mutableStateOf(false) }
    OutlinedTextField(
        value = value,
        onValueChange = onValueChange,
        label = { Text(label) },
        modifier = Modifier
            .fillMaxWidth()
            .height(inputHeight.dp),
        visualTransformation = if (isPassword && !passwordVisible) PasswordVisualTransformation() else VisualTransformation.None,
        trailingIcon = {
            if (isPassword) {
                IconButton(onClick = { passwordVisible = !passwordVisible }) {
                    Icon(
                        imageVector = if (passwordVisible) Icons.Filled.Visibility else Icons.Filled.VisibilityOff,
                        contentDescription = if (passwordVisible) "Hide password" else "Show password"
                    )
                }
            }
        }
    )
}
```

Adicione isPassword = true ao chamar EditInput para o campo de senha.

<img width="300" height="700" alt="image" src="https://github.com/user-attachments/assets/c28e01ab-5f9a-4152-8f5e-dc7d89e06b28" />

<img width="300" height="700" alt="image" src="https://github.com/user-attachments/assets/67c1f022-85ee-4e27-8978-0a39b3c7fe32" />


## [#8 - Bugfix: desabilitar botão de voltar para a tela de login - Marcos](https://github.com/NBO2001/DevTITANS-Hands-On-Android/issues/18)

- Botão de voltar desabilitado na view de listagem de senhas.
- Adicionei menssagem Toast.

<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/0ac8b630-8b19-4b77-861b-6356a3287321" />

Fixes:  #18
