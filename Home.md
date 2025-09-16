Welcome to the DevTITANS-Hands-On-Android wiki!

# Equipe 4

> Team
> - Roger Mateus França da Silva 
> - Dayvson dos Santos Silva - @userddsilva
> - Natanael Bezerra de Oliveira
> - MARCOS ANDRE ARAUJO COSTA
> - Tiago Dos Santos de Souza
> - Adriano Brandão Mourão

## [#6 -Banco de dados das Senhas](https://github.com/NBO2001/DevTITANS-Hands-On-Android/issues/6)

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


