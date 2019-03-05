# Sistema de Autenticación API Rest con Laravel 5.7

Este tiempo he estado desarrollando aplicaciones y servicios que permitan generar conectividad entre éstas. En una de las muchísimas lecturas y recopilación de posibilidades, me encontré con una serie de publicaciones (excelentemente bien escritas por [Alfredo Barron](https://medium.com/@alfredobarron) a quién recomiendo leer y seguir) que permiten, de una forma simple y directa, comenzar con el mundo API Rest con Laravel.

## 1. Partir con una instalación fresca y nueva de laravel

Para ello, entendiendo que ya manejas algo del framework y su documentación [más info: https://laravel.com/docs/5.7](https://laravel.com/docs/5.7) debes escribir en tu ventana de la consola/terminal (asegúrate de estar en la carpeta donde quieres que se genere este nuevo proyecto):

```bash
composer create-project --prefer-dist laravel/laravel rest-api-doc "5.7.*"
```

Puedes escoger el nombre que quieras… en este caso utilizaremos “my-api-rest” por ser muy descriptivo ;)

Recuerda que ahora debes ingresar a tu aplicación y configurar las variables de entorno (.env).

## 2. Configuración de espacios de nombre

Algo que he visto en la mayoría de proyectos en los que he participado o de alguna manera me han dado participación, es que en ninguno se toma en serio los `namespaces` mayormente tomando en cuenta que un sistema por muy pequeño que empiece, teniendo en cuenta la escalabilidad puede llegar a ser un sistema de gran envergadura, y sin un orden en la separación de las clases en base a su area, esto puede repercutir en grandes dolores de cabeza.

Lo primero que debemos hacer cuando se inicia un proyecto es ejecutar el comando `app:name` de artisan, mismo que nos permite asignarle un **namespace** raíz al proyecto, ya que laravel trae por defecto el **namespace** `App\`.

La sintaxis es la siguiente:

```bash
php artisan app:name IntelGUA
```

La salida que nos arroja el anterior comando:

```bash
Application namespace set!
Compiled views cleared!
Application cache cleared!
Route cache cleared!
Configuration cache cleared!
Compiled services and packages files removed!
Caches cleared successfully!
```

Una ves hecho esto podemos estar seguros que nuestro namespace quedara de la manera siguiente: `namespace IntelGUA\Http\Controllers`.

Debemos tomar en cuenta tambien que Laravel por defecto los modelos los trae en la raiz de la carpeta `app\` por lo que para mantener un orden basado en estandares es necesario crear en la raiz de dicha carpeta, una carpeta de nombre `Models\` y depositar el model `User` en dicha carpeta y todos los modelos que crearemos en adelante deben estar en dicha carpeta, para ello debemos hacer uso del comando `php artisan make:model` de la siguiente forma:

```bash
php artisan make:model Models\<TuModelo>
```

> **NOTA**: como se movio de lugar el model `User`, se deben actualizar todos los lugares en los que se hace referencia a el tomando en cuenta que se cambio el namespace.

## 3. Instala el paquete de autenticación API — Passport

Este paquete es fundamental ya que, como su nombre lo indica, Laravel posee un sistema tradicional de autenticación pero, para el caso del desarrollo de una API, Laravel ofrece algo específico. Laravel Passport.

Las APIs utilizan típicamente tokens para autenticar usuarios pero no para mantener las sesiones entre los requests. Laravel ayuda a que la autenticación a través de la API sea muy simple con Laravel Passport, sistema que provee una implementación total de OAuth2 para tu aplicación de Laravel.

Seguiremos los pasos indicados en la documentación oficial [https://laravel.com/docs/5.7/passport](https://laravel.com/docs/5.7/passport)

### a. Comienza la instalación a través del manejador de paquetes, composer, a través del comando:

```bash
composer require laravel/passport
```

### b. Realizar la migración

```bash
php artisan migrate
```

Luego de ejecutar el anterior comando, obtenemos la siguiente salida en consola:

```bash
Migration table created successfully.
Migrating: 2014_10_12_000000_create_users_table
Migrated:  2014_10_12_000000_create_users_table
Migrating: 2014_10_12_100000_create_password_resets_table
Migrated:  2014_10_12_100000_create_password_resets_table
Migrating: 2016_06_01_000001_create_oauth_auth_codes_table
Migrated:  2016_06_01_000001_create_oauth_auth_codes_table
Migrating: 2016_06_01_000002_create_oauth_access_tokens_table
Migrated:  2016_06_01_000002_create_oauth_access_tokens_table
Migrating: 2016_06_01_000003_create_oauth_refresh_tokens_table
Migrated:  2016_06_01_000003_create_oauth_refresh_tokens_table
Migrating: 2016_06_01_000004_create_oauth_clients_table
Migrated:  2016_06_01_000004_create_oauth_clients_table
Migrating: 2016_06_01_000005_create_oauth_personal_access_clients_table
Migrated:  2016_06_01_000005_create_oauth_personal_access_clients_table
```

La migración generará las tablas que necesitará tu aplicación para almacenar los clientes y sus token de acceso. En tu base de datos se pueden ver todas las tablas que genera el comando.

### c. Instalación y generación de las llaves

Luego, debes ejecutar el comando `passport:install`. Este comando creará las llaves de encriptación necesarias para generar los tokens de acceso. Adicionalmente el comando creará el “personal access” y “password grant” de los clientes que se usarán para generar los tokens de acceso:

```bash
php artisan passport:install
```

### d. Configurar Passport

Luego de ejecutar este comando, hay que agregar el trait `Laravel\Passport\HasApiTokens` al modelo `IntelGUA\Models\User`. Este Trait provee algunos métodos de ayuda a tu modelo que te permitirán inspeccionar al token y scope de los usuarios autenticados:

```php
<?php

namespace IntelGUA\Models;

use Laravel\Passport\HasApiTokens;
use Illuminate\Notifications\Notifiable;
use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
use HasApiTokens, Notifiable;

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'email', 'password',
    ];

    /**
     * The attributes that should be hidden for arrays.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];

    /**
     * The attributes that should be cast to native types.
     *
     * @var array
     */
    protected $casts = [
        'email_verified_at' => 'datetime',
    ];

}
```

Luego tu deberás llamar al método `Passport::routes` dentro del método `boot` en tu `app/Providers/AuthServiceProvider`. Este método registrará las rutas necesarias para emitir tokens de acceso y revocar tokens de acceso, clientes y tokens de acceso personal:

```php
<?php

namespace IntelGUA\Providers;

use Laravel\Passport\Passport;
use Illuminate\Support\Facades\Gate;
use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;

class AuthServiceProvider extends ServiceProvider
{
    /**
     * The policy mappings for the application.
     *
     * @var array
     */
    protected $policies = [
        'IntelGUA\Model' => 'IntelGUA\Policies\ModelPolicy',
    ];

    /**
     * Register any authentication / authorization services.
     *
     * @return void
     */
    public function boot()
    {
        $this->registerPolicies();
        Passport::routes();
        //
    }
}
```

Para terminar en tu archivo de configuración `config/auth.php`, tu deberás ajustar la opción del `driver` de la autenticación de la `api` en el ‘guards’ a `passport`. Esto le indicará a tu aplicación que use el TokenGuard de Passport al autenticar las solicitudes API entrantes:

```php
/*
    |--------------------------------------------------------------------------
    | Authentication Guards
    |--------------------------------------------------------------------------
    |
    | Next, you may define every authentication guard for your application.
    | Of course, a great default configuration has been defined for you
    | here which uses session storage and the Eloquent user provider.
    |
    | All authentication drivers have a user provider. This defines how the
    | users are actually retrieved out of your database or other storage
    | mechanisms used by this application to persist your user's data.
    |
    | Supported: "session", "token"
    |
    */

    'guards' => [
        'web' => [
            'driver' => 'session',
            'provider' => 'users',
        ],

        'api' => [
            'driver' => 'token',
            'provider' => 'users',
        ],
    ],

```

## 4. Creación de las rutas de la API

A continuación lo que se requiere es la creación de las rutas necesarias para tu api. Para ello debes ingresar al servicio de rutas que Laravel provee en forma exclusiva para una api `routes/api.php`

```php
<?php
use Illuminate\Http\Request;
Route::group(['prefix' => 'auth'], function () {
    Route::post('login', 'AuthController@login');
    Route::post('signup', 'AuthController@signup');

    Route::group(['middleware' => 'auth:api'], function() {
        Route::get('logout', 'AuthController@logout');
        Route::get('user', 'AuthController@user');
    });
});
```

## 5. Creación del controlador para la autenticación

Al visualizar las rutas que hemos generado más arriba podrás notar que se especifica un controlador que aún no hemos creado. Para ello deberemos crear dicho controlador a través del comando:

```php
php artisan make:controller AuthController
```

Luego, deberemos crear cada uno de los métodos que estamos llamando:

signup / login / logout / user

Para ello escribiremos dentro del controlador lo siguiente:

```php
<?php

namespace IntelGUA\Http\Controllers;

use IntelGUA\Models\User;
use Carbon\Carbon;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

class AuthController extends Controller
{
    public function signup(Request $request)
    {
        $request->validate([
            'name'     => 'required|string',
            'email'    => 'required|string|email|unique:users',
            'password' => 'required|string|confirmed',
        ]);

        $user = new User([
            'name'     => $request->name,
            'email'    => $request->email,
            'password' => bcrypt($request->password),
        ]);

        $user->save();

        return response()->json(
            [
                'message' => 'Usuario creado satisfactoriamente!'
            ],
            201
        );
    }
    public function login(Request $request)
    {
        $request->validate([
            'email'       => 'required|string|email',
            'password'    => 'required|string',
            'remember_me' => 'boolean',
        ]);

        $credentials = request(['email', 'password']);

        if (!Auth::attempt($credentials)) {
            return response()->json(
                [
                    'message' => 'Sin autorización'
                ],
                401
            );
        }

        $user = $request->user();

        $tokenResult = $user->createToken('Personal Access Token');

        $token = $tokenResult->token;

        if ($request->remember_me) {
            $token->expires_at = Carbon::now()->addWeeks(1);
        }

        $token->save();

        return response()->json([
            'access_token' => $tokenResult->accessToken,
            'token_type'   => 'Bearer',
            'expires_at'   => Carbon::parse($tokenResult->token->expires_at)
                ->toDateTimeString(),
        ]);
    }

    public function logout(Request $request)
    {
        $request->user()->token()->revoke();
        return response()->json(['message' => 'Cierre de sesión exitoso.']);
    }

    public function user(Request $request)
    {
        return response()->json($request->user());
    }
}

```

Desde este punto en adelante, tu aplicación está plenamente funcional y operativa. Solo necesitas correr tu sitio en el ambiente local que tengas (homestead, valet, single server o cualquier otro entorno). En el caso de un servidor simple o directo, basta con escribir el comando:

```bash
php artisan serve
```

Para las pruebas, utilicé Postman (tiene opción para extensión en chrome o como app). Más info: https://www.getpostman.com/

Para la correcta utilización, hay que configurar las siguientes dos cabeceras:

```
Content-Type: application/json
X-Requested-With: XMLHttpRequest
```

![Configuración de cabeceras](./img/setting-headers.png)

### Creación de usuario / signup

![Configuración de cabeceras](./img/signup_success.png)

### Ingreso de usuario / login

El “token_type” entregado es Bearer ([más info](https://security.stackexchange.com/questions/108662/why-is-bearer-required-before-the-token-in-authorization-header-in-a-http-re)).

![Configuración de cabeceras](./img/login_success.png)

y si hubiera algun error en los datos de autenticación el resultado seria el siguiente:

![Configuración de cabeceras](./img/login_fail.png)

### Visualización de usuario
