# Controller - @Controller
- @RequestMapping("/") -> Devuelve una vista con el path indicado, por defecto con método GET.
- @RequestMapping(path = "/", method = RequestMethod.POST)
  * Devuelve una vista.
  * path  -> indica la ruta para obtener dicha vista.
  * method -> indica el método de enviar los parámetros de los formularios.
    * POST
    * GET
- @GetMapping("/"): Devuelve una vista con el path indicado, por defecto con método GET.
- @PostMapping("/"): Devuelve una vista con el path indicado, por defecto con método POST.

Nota: Si ponemos estas etiquetas al principio de la clase añade el mismo path a todos los métodos.
