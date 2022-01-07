# config
## env
This toml file defines configuration folders per environment.

For web applications when env is determined automatically, the format is:

```
<domain name><port> = <config folder> 
e.g.
"dev.example.com80" = "devel"
```
For CLI applicationd or for web applications when enivroment is determined manually, the format is:
```
<environment name> = <config folder>
e.g.
"my_env_var" = "prod"
```
## routes
Routing configuration is achieved by Symfony's routing component.
For more  [information.](https://symfony.com/doc/current/routing.html)


## services
* Services configuration is achieved by Symfony's dependency injection component.
* This is a sample file which consists of common options which may be widely need.

* [service container](https://symfony.com/doc/current/service_container.html)
* [how to import configuration files/resources](https://symfony.com/doc/current/service_container/import.html)
* [the dependencylnjection component](https://symfony.com/doc/current/components/dependency_injection.html)

Setting default options for services:
```ruby
 $services = $configurator->services()->defaults()->autoconfigure()->autowire();
```
Class Registration:

```ruby
$services->load('App\\', '../../src/*');

```
Controller Registration. Those have to be public:

```ruby
$services->load('App\\Controller\\', '../../src/Controller/*')->public();
```
# public

## .htaccess

Use the front controller as index file. It serves as a fallback solution when
every other rewrite/redirect fails
**(e.g. in an aliased environment without
mod_rewrite)** Additionally, this reduces the matching process for the
start page (path "/") because otherwise Apache will apply the rewriting rules
to each configured DirectoryIndex file  **(e.g. index.php, index.html, index.pl).** DirectoryIndex index.php

 By default, Apache does not evaluate symbolic links if you did not enable this
 feature in your server configuration. Uncomment the following line if you
install assets as symlinks or if you experience problems related to symlinks
when compiling LESS/Sass/CoffeScript assets.
 Options FollowSymlinks.

Disabling MultiViews prevents unwanted negotiation
`e.g. "/index" should not resolve
to the front controller "/index.php" but be rewritten to "/index.php/index".`

Determine the RewriteBase automatically and set it as environment variable.
     If you are using Apache aliases to do mass virtual hosting or installed the
     project in a subdirectory, the base path will be prepended to allow proper
    resolution of the index.php file and to redirect to the correct URI. It will
     work in environments without path prefix as well, providing a safe, one-size
     fits all solution. But as you do not need it in this case, you can comment
     the following 2 lines to eliminate the overhead.

```ruby 
 RewriteCond %{REQUEST_URI}::$1 ^(/.+)/(.*)::\2$
 RewriteRule ^(.*) - [E=BASE:%1]

 ```
Sets the HTTP_AUTHORIZATION header removed by Apache

```ruby 
 RewriteCond %{HTTP:Authorization} .
 RewriteRule ^ - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]


```

 Redirect to URI without front controller to prevent duplicate content
 (with and without `/index.php`). Only do this redirect on the initial
 rewrite by Apache and not on subsequent cycles. Otherwise we would get an
 endless redirect loop (request -> rewrite to front controller ->
 redirect -> request -> ...).
 So in case you get a "too many redirects" error or you always get redirected
 to the start page because your Apache does not expose the REDIRECT_STATUS
 environment variable, you have 2 choices:
 * disable this feature by commenting the following 2 lines or
 *  use Apache >= 2.3.9 and replace all L flags by END flags and remove the following RewriteCond (best solution)

```ruby
RewriteCond %{ENV:REDIRECT_STATUS} ^$
RewriteRule ^index\.php(?:/(.*)|$) %{ENV:BASE}/$1 [R=301,L]
```
If the requested filename exists, simply serve it.
We only want to let Apache serve files and not directories.

```ruby 
RewriteCond %{REQUEST_FILENAME} -f
RewriteRule ^ - [L]

```
Rewrite all other queries to the front controller.

```ruby
RewriteRule ^ %{ENV:BASE}/index.php [L]
```
## index.php

https://github.com/erdemuncuoglu/mvc4us/blob/6965653a9fce4c0d3713bdd60ff1ece3cc012190/public/index.php


# src
## ArrayUtils

Improved version of PHP built-in function array_merge_recursive().


param array $array1

param array $array2

return array

author Daniel <daniel (at) danielsmedegaardbuus (dot) dk>

author Gabriel Sobrinho <gabriel (dot) sobrinho (at) gmail (dot) com>

[link](https://www.php.net/manual/en/function.array-merge-recursive.php#92195)




Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.








































