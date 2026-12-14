<?php
declare(strict_types=1);

// ============================ CONFIGURACIÓN ============================
const SITE_ROOT    = '/var/www/site';            // tu web (carpeta app/)
const USERS_FILE   = '/var/www/auth/users.php';  // usuarios y hashes
const SESSION_NAME = 'miweb_sid';
const SESSION_TTL  = 28800;                      // inactividad máxima: 8 h
const MAX_FAILS    = 5;                          // intentos fallidos...
const LOCK_SECS    = 900;                        // ...en 15 min = bloqueo
const EXEC_EXT     = ['php'];                    // extensiones que se ejecutan
                                                 // (añade 'html' si quieres PHP dentro de .html)
const DENY_EXT     = ['bak', 'sql', 'log', 'ini', 'env', 'conf', 'sh',
                      'inc', 'phtml', 'phar', 'htpasswd'];

// ============================ UTILIDADES ===============================
function e(string $s): string {
    return htmlspecialchars($s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

function redirect(string $to, int $code = 302): never {
    header('Location: ' . $to, true, $code);
    exit;
}

function fail(int $code, string $msg): never {
    http_response_code($code);
    header('Content-Type: text/html; charset=utf-8');
    header('Cache-Control: no-store');
    header('X-Content-Type-Options: nosniff');
    echo '<!doctype html><meta charset="utf-8"><title>' . $code . '</title>'
       . '<p style="font-family:sans-serif">' . e($msg) . '</p>';
    exit;
}

function is_https(): bool {
    return (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off')
        || (($_SERVER['HTTP_X_FORWARDED_PROTO'] ?? '') === 'https');
}

function client_ip(): string {
    $ip = $_SERVER['REMOTE_ADDR'] ?? '0.0.0.0';
    $is_private = filter_var($ip, FILTER_VALIDATE_IP,
        FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE) === false;
    // Detrás de Caddy (IP privada) se usa la IP real que él indica
    if ($is_private && !empty($_SERVER['HTTP_X_FORWARDED_FOR'])) {
        $first = trim(explode(',', $_SERVER['HTTP_X_FORWARDED_FOR'])[0]);
        if (filter_var($first, FILTER_VALIDATE_IP)) {
            return $first;
        }
    }
    return $ip;
}

function fail_file(): string {
    return sys_get_temp_dir() . '/miweb_fail_' . sha1(client_ip());
}

function recent_fails(): array {
    $f = fail_file();
    if (!is_file($f)) {
        return [];
    }
    $t = json_decode((string)@file_get_contents($f), true);
    if (!is_array($t)) {
        return [];
    }
    $limit = time() - LOCK_SECS;
    return array_values(array_filter($t, fn($x) => is_int($x) && $x > $limit));
}

function is_locked(): bool {
    return count(recent_fails()) >= MAX_FAILS;
}

function register_fail(): void {
    $t = recent_fails();
    $t[] = time();
    @file_put_contents(fail_file(), json_encode($t), LOCK_EX);
}

function clear_fails(): void {
    @unlink(fail_file());
}

function safe_next(mixed $n): string {
    if (!is_string($n) || $n === '' || $n[0] !== '/'
        || str_starts_with($n, '//') || str_contains($n, '\\')
        || preg_match('/[\x00-\x1f]/', $n)
        || str_starts_with($n, '/_login') || str_starts_with($n, '/_logout')) {
        return '/';
    }
    return $n;
}

function login_page(string $msg = '', int $code = 200, string $next = '/'): never {
    http_response_code($code);
    header('Content-Type: text/html; charset=utf-8');
    header('Cache-Control: no-store');
    header('X-Content-Type-Options: nosniff');
    header('X-Frame-Options: DENY');
    header('Referrer-Policy: no-referrer');
    header("Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'; "
         . "form-action 'self'; base-uri 'none'; frame-ancestors 'none'");
    $csrf = e((string)($_SESSION['csrf'] ?? ''));
    $err  = $msg !== '' ? '<p class="err">' . e($msg) . '</p>' : '';
    $nxt  = e($next);
    echo <<<HTML
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex, nofollow">
<title>Acceso privado</title>
<style>
:root{--bg:#f4f5f7;--card:#fff;--text:#1b1f24;--muted:#5b6670;--line:#cfd6dd;--accent:#2563eb;--err:#b42318}
@media (prefers-color-scheme:dark){:root{--bg:#14171a;--card:#1d2226;--text:#e8ecef;--muted:#9aa5ae;--line:#38424a;--accent:#5b8def;--err:#ff8a80}}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;display:grid;place-items:center;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
form{width:min(92vw,340px);background:var(--card);padding:28px;border:1px solid var(--line);border-radius:12px}
h1{margin:0 0 4px;font-size:1.25rem}
p.sub{margin:0 0 20px;color:var(--muted);font-size:.9rem}
label{display:block;margin:12px 0 4px;font-size:.85rem;color:var(--muted)}
input[type=text],input[type=password]{width:100%;padding:10px;border:1px solid var(--line);border-radius:8px;background:transparent;color:var(--text);font-size:1rem}
input:focus{outline:2px solid var(--accent);outline-offset:1px}
button{width:100%;margin-top:20px;padding:11px;border:0;border-radius:8px;background:var(--accent);color:#fff;font-size:1rem;cursor:pointer}
.err{margin:0 0 8px;color:var(--err);font-size:.9rem}
</style>
</head>
<body>
<form method="post" action="/_login" autocomplete="on">
<h1>Acceso privado</h1>
<p class="sub">Introduce tus credenciales para continuar.</p>
{$err}
<input type="hidden" name="csrf" value="{$csrf}">
<input type="hidden" name="next" value="{$nxt}">
<label for="user">Usuario</label>
<input id="user" name="user" type="text" autocomplete="username" autocapitalize="none" required autofocus>
<label for="pass">Contraseña</label>
<input id="pass" name="pass" type="password" autocomplete="current-password" required>
<button type="submit">Entrar</button>
</form>
</body>
</html>
HTML;
    exit;
}

function send_file(string $file, string $type): never {
    $size  = (int)filesize($file);
    $mtime = (int)filemtime($file);
    $etag  = '"' . dechex($mtime) . '-' . dechex($size) . '"';

    header('Content-Type: ' . $type);
    header('X-Content-Type-Options: nosniff');
    header('Cache-Control: private, no-cache');
    header('ETag: ' . $etag);
    header('Last-Modified: ' . gmdate('D, d M Y H:i:s', $mtime) . ' GMT');
    header('Accept-Ranges: bytes');

    if (($_SERVER['HTTP_IF_NONE_MATCH'] ?? '') === $etag) {
        http_response_code(304);
        exit;
    }

    $start = 0;
    $end   = $size - 1;
    if (isset($_SERVER['HTTP_RANGE'])
        && preg_match('/^bytes=(\d*)-(\d*)$/', $_SERVER['HTTP_RANGE'], $m)
        && ($m[1] !== '' || $m[2] !== '')) {
        if ($m[1] === '') {
            $start = max(0, $size - (int)$m[2]);
        } else {
            $start = (int)$m[1];
            if ($m[2] !== '') {
                $end = min($end, (int)$m[2]);
            }
        }
        if ($start > $end || $start >= $size) {
            http_response_code(416);
            header('Content-Range: bytes */' . $size);
            exit;
        }
        http_response_code(206);
        header('Content-Range: bytes ' . $start . '-' . $end . '/' . $size);
    }

    header('Content-Length: ' . max(0, $end - $start + 1));
    if (($_SERVER['REQUEST_METHOD'] ?? 'GET') === 'HEAD') {
        exit;
    }

    set_time_limit(0);
    $fh = fopen($file, 'rb');
    if ($fh === false) {
        exit;
    }
    fseek($fh, $start);
    $left = $end - $start + 1;
    while ($left > 0 && !feof($fh)) {
        $chunk = fread($fh, (int)min(65536, $left));
        if ($chunk === false || $chunk === '') {
            break;
        }
        echo $chunk;
        $left -= strlen($chunk);
        flush();
    }
    fclose($fh);
    exit;
}

function run_php(string $file): never {
    chdir(dirname($file));
    (static function () use ($file): void {
        require $file;
    })();
    exit;
}

// ============================ PETICIÓN =================================
$method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
$uri    = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH);
$uri    = is_string($uri) && $uri !== '' ? $uri : '/';
$path   = rawurldecode($uri);

// ============================ SESIÓN ===================================
ini_set('session.gc_maxlifetime', (string)SESSION_TTL);
ini_set('session.use_strict_mode', '1');
ini_set('session.use_only_cookies', '1');
session_name(SESSION_NAME);
session_set_cookie_params([
    'lifetime' => 0,
    'path'     => '/',
    'secure'   => is_https(),
    'httponly' => true,
    'samesite' => 'Lax',
]);

if (isset($_COOKIE[SESSION_NAME]) || $path === '/_login') {
    session_start();
    if (!empty($_SESSION['user'])
        && time() - (int)($_SESSION['last'] ?? 0) > SESSION_TTL) {
        $_SESSION = [];
        session_regenerate_id(true);
    }
}
$logged = session_status() === PHP_SESSION_ACTIVE && !empty($_SESSION['user']);

// ============================ /_logout =================================
if ($path === '/_logout') {
    if (session_status() === PHP_SESSION_ACTIVE) {
        $_SESSION = [];
        $p = session_get_cookie_params();
        setcookie(SESSION_NAME, '', [
            'expires'  => time() - 42000,
            'path'     => $p['path'],
            'secure'   => $p['secure'],
            'httponly' => true,
            'samesite' => 'Lax',
        ]);
        session_destroy();
    }
    header('Cache-Control: no-store');
    redirect('/_login');
}

// ============================ /_login ==================================
if ($path === '/_login') {
    if ($logged && $method === 'GET') {
        redirect(safe_next($_GET['next'] ?? '/'));
    }
    if (empty($_SESSION['csrf'])) {
        $_SESSION['csrf'] = bin2hex(random_bytes(32));
    }

    if ($method !== 'POST') {
        login_page('', 200, safe_next($_GET['next'] ?? '/'));
    }

    $next = safe_next($_POST['next'] ?? '/');

    if (!hash_equals((string)$_SESSION['csrf'], (string)($_POST['csrf'] ?? ''))) {
        login_page('La página caducó. Inténtalo de nuevo.', 400, $next);
    }
    if (is_locked()) {
        login_page('Demasiados intentos. Espera unos minutos.', 429, $next);
    }

    $user  = substr(trim((string)($_POST['user'] ?? '')), 0, 100);
    $pass  = substr((string)($_POST['pass'] ?? ''), 0, 1000);
    $users = is_file(USERS_FILE) ? require USERS_FILE : [];
    if (!is_array($users)) {
        $users = [];
    }

    $known = isset($users[$user]) && is_string($users[$user]);
    $hash  = $known ? $users[$user] : password_hash('relleno', PASSWORD_DEFAULT);
    $ok    = password_verify($pass, $hash) && $known;

    if (!$ok) {
        register_fail();
        usleep(random_int(300000, 700000));
        login_page('Usuario o contraseña incorrectos.', 401, $next);
    }

    clear_fails();
    session_regenerate_id(true);
    $_SESSION['user'] = $user;
    $_SESSION['last'] = time();
    $_SESSION['csrf'] = bin2hex(random_bytes(32));
    redirect($next);
}

// ============================ SIN SESIÓN ===============================
if (!$logged) {
    header('Cache-Control: no-store');
    $wants_html = str_contains($_SERVER['HTTP_ACCEPT'] ?? '', 'text/html');
    if (in_array($method, ['GET', 'HEAD'], true) && $wants_html) {
        redirect('/_login?next=' . rawurlencode($_SERVER['REQUEST_URI'] ?? '/'));
    }
    redirect('/_login');
}

// ============================ CON SESIÓN ===============================
$_SESSION['last'] = time();
session_write_close();   // libera el bloqueo para peticiones en paralelo

if (strpos($path, "\0") !== false) {
    fail(400, 'Petición no válida.');
}

$root = realpath(SITE_ROOT);
if ($root === false) {
    fail(500, 'El sitio no está montado en ' . SITE_ROOT);
}

$rel = ltrim($path, '/');
foreach (explode('/', $rel) as $seg) {
    if ($seg !== '' && $seg[0] === '.') {       // .env, .git, .htaccess, ..
        fail(404, 'No encontrado.');
    }
}

$target = realpath($root . '/' . $rel);
if ($target === false
    || ($target !== $root && !str_starts_with($target, $root . '/'))) {
    fail(404, 'No encontrado.');
}

if (is_dir($target)) {
    if (!str_ends_with($uri, '/')) {
        $qs = $_SERVER['QUERY_STRING'] ?? '';
        redirect($uri . '/' . ($qs !== '' ? '?' . $qs : ''));
    }
    $found = null;
    foreach (['index.php', 'index.html', 'index.htm'] as $idx) {
        if (is_file($target . '/' . $idx)) {
            $found = $target . '/' . $idx;
            break;
        }
    }
    if ($found === null) {
        fail(404, 'No encontrado.');
    }
    $target = $found;
}

if (!is_file($target) || !is_readable($target)) {
    fail(404, 'No encontrado.');
}

$ext = strtolower(pathinfo($target, PATHINFO_EXTENSION));
if (in_array($ext, DENY_EXT, true)) {
    fail(404, 'No encontrado.');
}

if (in_array($ext, EXEC_EXT, true)) {
    run_php($target);
}

if (!in_array($method, ['GET', 'HEAD'], true)) {
    fail(405, 'Método no permitido.');
}

$mime = [
    'html' => 'text/html; charset=utf-8',
    'htm'  => 'text/html; charset=utf-8',
    'css'  => 'text/css; charset=utf-8',
    'js'   => 'text/javascript; charset=utf-8',
    'mjs'  => 'text/javascript; charset=utf-8',
    'json' => 'application/json',
    'map'  => 'application/json',
    'webmanifest' => 'application/manifest+json',
    'txt'  => 'text/plain; charset=utf-8',
    'xml'  => 'application/xml',
    'svg'  => 'image/svg+xml',
    'png'  => 'image/png',
    'jpg'  => 'image/jpeg',
    'jpeg' => 'image/jpeg',
    'gif'  => 'image/gif',
    'webp' => 'image/webp',
    'avif' => 'image/avif',
    'ico'  => 'image/x-icon',
    'pdf'  => 'application/pdf',
    'woff' => 'font/woff',
    'woff2'=> 'font/woff2',
    'ttf'  => 'font/ttf',
    'otf'  => 'font/otf',
    'mp3'  => 'audio/mpeg',
    'ogg'  => 'audio/ogg',
    'wav'  => 'audio/wav',
    'mp4'  => 'video/mp4',
    'webm' => 'video/webm',
];
send_file($target, $mime[$ext] ?? 'application/octet-stream');
