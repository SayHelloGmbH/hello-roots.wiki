The [Shyify Package](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Package/Shyify.php) uses 
a PHP search-and-replace regex to replace all instances of the `~` (tilde) character 
with `&shy;`. The shy character is an invisible HTML character which automatically turns 
into a hyphen when a word needs to be split and wrapped onto a new line. This allows an author 
to specifically define where a long word may be broken.

## Examples

* `Daten~schutz~erklärung`
* `Rindfleisch~etikettierungs~überwachungs~aufgaben~übertragungs~gesetz`