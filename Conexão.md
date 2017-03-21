<pre>

header('Content-Type: text/html; charset=utf-8');
ini_set('default_charset','UTF-8');

define( 'MYSQL_HOST', 'host' );
define( 'MYSQL_USER', 'login' );
define( 'MYSQL_PASSWORD', 'senha' );
define( 'MYSQL_DB_NAME', 'nome_db' );

try
{
    $PDO = new PDO( 'mysql:host=' . MYSQL_HOST . ';dbname=' . MYSQL_DB_NAME, MYSQL_USER, MYSQL_PASSWORD,
    array(
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION, 
                PDO::ATTR_PERSISTENT => false,
                PDO::ATTR_EMULATE_PREPARES => false,
                PDO::MYSQL_ATTR_INIT_COMMAND => 'SET NAMES utf8',
            ) );
}
catch ( PDOException $e )
{
    echo 'Erro ao conectar com o MySQL: ' . $e->getMessage();
}

</pre>