The [Shyify Package](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Package/Shyify.php) uses 
a PHP search-and-replace regex to replace all instances of the `~` (tilde) character 
with `&shy;`. The shy character is an invisible HTML character which automatically turns 
into a hyphen when a word needs to be split and wrapped onto a new line. This allows an author 
to specifically define where a long word may be broken.

See the code for details of which strings will be parsed by this function.

## Examples

* `Datenschutz~erklärung`
* `Kraftfahrzeug-~Haftpflicht~versicherung`