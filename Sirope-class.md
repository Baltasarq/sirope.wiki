## Creation
Para crear un objeto **Sirope**, puede hacerse parámetros, con lo que toma todas las opciones por defecto, o pasándole un objeto **Redis**.
- Examples
    - `s = Sirope()`
    - `r = Redis(); s = Sirope(r)`
    - *In order to create a **Sirope** object, you can do it without parameters (so all default parameters are taken), or passing a **Redis** object.*

## Members
- **`save(obj) -> OID`**: Guarda un objeto en la base de datos de Redis, de manera que queda almacenado con un nuevo **[[OID|OID class]]**. Este OID es retornado por la función.
    - `Sirope().save(Person("Baltasar"))` 
    - *Stores a new object in the Redis database, so a new **[[OID|OID class]]** is assigned. This OID is returned by the function.*

- **`load(oid: OID)`**: Devuelve el objeto al que le corresponde el [[OID|OID class]] dado.
    - `p = Sirope().load(OID.from_pair((full_name_for_obj(Person), 0)))` 
    - *Returns the object corresponding to the given [[OID|OID class]].*

- **`exists(oid: OID): bool`**: Determina (devuelve True o False), si un objeto está guardado, según el [[OID|OID class]] dado.
    - `"exists" if Sirope().exists(OID.from_pair((full_name_for_obj(Person), 0))) else "does not exist"`
    - *Determines whether an object exists or not, given its **[[OID|OID class]]**.*

- **`delete(oid: OID)`**: Elimina un objeto, dado su correspondiente [[OID|OID class]].
    - `Sirope().delete(OID.from_pair((full_name_for_obj(Person), 0)))`
    - *Deletes an object given its [[OID|OID class]].*

- **`num_objs(cls: type) -> int`**: Devuelve el número de objetos almacenado para una clase dada.
    - `num = Sirope().num_objs(Person)`
    - *Returns the number of objects stored for a given class.*

- **`load_all(cls: type) -> list[object]`**: Devuelve todos los objetos almacenados para una clase dada.
    - `list_persons = Sirope().load_all(Person)`
    - *Returns a list with all the objects stored for a given class.*

- **`load_multi(cls: type, oids: list[OID]) -> list[cls]`**: Devuelve todos los objetos almacenados que se corresponden con alguno de los [[OID|OID class]] pasados en la lista dada.
    - `list_persons = Sirope().load_multi(Person, [OID.from_pair((full_name_for_obj(Person), 0), OID.from_pair((full_name_for_obj(Person), 1)])`
    - *Returns a list with all the objects stored for a given class.*

- **`load_all_keys(cls: type) -> list[OID]`**: Devuelve todos los [[OID|OID class]] de los objetos almacenados de la clase dada.
    - `list_oid_persons = Sirope().load_all_keys(Person)`
    - *Returns a list with all the keys for the objects stored pertaining to a given class.*

- **`enumerate(cls: type) -> Iter[cls]`**: Devuelve en un iterable todos los objetos almacenados de la clase dada.
    - `list_persons = list(Sirope().enumerate(Person, lambda p: p.name == "Baltasar"))`
    - *Returns an iterable with all the objects stored pertaining to a given class.*

- **`filter(cls: type, pred: Callable) -> Iter[cls]`**: Devuelve en un iterable todos los objetos almacenados de la clase dada, que cumplan la función `pred` dada. Este `pred` debe aceptar un objeto de la clase dada, y retornar True o False.
    - `list_persons = list(Sirope().filter(Person, lambda p: p.name == "Baltasar"))`
    - *Returns an iterable with all the objects stored pertaining to a given class, that also are complaint with the `pred` function (i.e., the `pred` function accepts an object of the class and returns True or False).*

- **`find_first(cls: type, pred: Callable) -> object`**: Devuelve el primer objeto que cumpla el predicado de entre todos los objetos almacenados de la clase dada. Este `pred` debe aceptar un objeto de la clase dada, y retornar True o False. Si no es encontrado, retorna None.
    - `nice_person = Sirope().find_first(Person, lambda p: p.name == "Baltasar")`
    - *Returns an the first object that is compliant with the predicate from among all the objects stored pertaining to a given class (i.e., the `pred` function accepts an object of the class and returns True or False). When not found, returns None.*

- **`build_safe_for_oid(oid: OID) -> str`**: Devuelve la identificación segura para un objeto, dado su [[OID|OID class]].
    - `soid = Sirope.build_safe_for_oid(p.__oid__)`
    - *Returns the safe identification for an object, given its [[OID|OID class]].*

- **`get_oid_from_safe(soid: str) -> OID`**: Devuelve el [[OID|OID class]] de un objeto, dada su identificación segura.
    - `p = Sirope().load(Sirope.get_oid_from_safe(soid))`
    - *Returns the [[OID|OID class]] given a string with a safe identification.*

