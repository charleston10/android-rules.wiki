# Documentação de Code Style

## Ordem das implementações da classe
- Constants
- Fields
- Constructors
- Override methods and callbacks (public or private)
- Public methods
- Private methods
- Inner classes or interfaces

## Android Resource Naming
*  Todos os nomes de resource seguir a seguinte convenção `<WHERE>_<WHAT>_<DESCRIPTION>`
    - investiment_txt_balance
    - login_lbl_user
    - login_btn_access
* Layouts: `<WHAT>_<DESCRIPTION>.xml`
    - investiment_deposit.xml
    - investiment_rescue.xml
* Variáveis `<WHAT>_<DESCRIPTION>` com CamelCase
    - btnDeposit
    - txtRescue
    - listValue
Observação: Criar variável com nome descritivo exemplo: Intent intento, Double value
Não fazer: variável com o nome i (Intent i, Int i)-> i pode representar inúmeras atividades, Intent, Índex, Iteração etc

## Intents

Cada classe ou fragmento ficara responsável por sua própria instancia, sendo assim o recebimento de valores e atribuição de suas propriedades ficara implícito dentro dela
Para passagem de valores o nome da variável para obter dados do pacote devera seguir com o prefixo
EXTRA_ para Activity
ARG_ para Fragment

Exemplo: EXTRA_USER, ARG_USER

Abaixo segue um exemplo de atribuição de valores passados via intento de maneira implícita na Activity

    public class Login extends AppCompactActivity {
	  private static final String EXTRA_USER = "EXTRA_USER"

	  public static Intent getStartIntent(Context context){
		return new Intent(context, Login.class);
	  }

	  public static Intent getStartIntent(Context context, User user){
		Intent intent = new Intent(context, Login.class);
		intent.putSerializable(EXTRA_USER, user);
		return intent;
	  }

	  @override
	  public void onCreate(Bundle savedIntansce){
		Bundle bundle = getIntent().getExtras()
		User user = (User) bundle.getSerializable(EXTRA_USER)
	  }
     }

_Como usar:_

``startActivity(Login.getStartIntent(this));``

``startActivity(Login.getStartIntent(this, user));``

## Regras

### Métodos curtos
Criar métodos curtos de responsabilidade única para facilitar a manutenção e entendimento do código

    private void onRequest(){
   	  api.request(data).callback(…
		success(result){
			onSuccess(result)
		}

		error {
			onError(result, error)
		}
	  );
    }

   ``private void onSuccess(result){	
        //handle result
   }``

   ``private void onError(result, error){	
      //handle error
   }``

## Nunca ignorar Exceptions
    try {
        serverPort = Integer.parseInt(value);
    } catch (NumberFormatException e) { }

## Nunca criar exceções genéricas
    try {
       someComplicatedIOFunction();        //throw IOException
       someComplicatedParsingFunction();   //throw ParsingException
       someComplicatedSecurityFunction();  //throw SecurityException
    } catch (Exception e) {               
       handleError(); // with one generic handler!
    }

## TODO
Utilizar TODO em ultima instancia, apenas utilizar quando ha um impedimento sobre o código para ser refatorado em outro momento

## Hungary Annotation
Não utilizar Hungary annotation aplicando prefixos em nomes de classes, variáveis e arquivos

* mVariavel
* IOnClickListener
* INameClass / FClass