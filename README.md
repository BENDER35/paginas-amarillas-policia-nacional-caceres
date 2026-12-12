# 📒 Páginas Amarillas de la Policía Nacional de Cáceres

Buscador de **datos de contacto** y **personas de referencia** de la Policía Nacional de Cáceres (Cáceres), con dos versiones equivalentes:

| Plataforma | Tecnología | Carpeta | Ejecutable |
|---|---|---|---|
| 🐧 **Linux** | ☕ Java 17+ (sin dependencias) | [`linux-java/`](linux-java/) | `buscador.jar` |
| 🪟 **Windows** | .NET 8 (C#) | [`windows-dotnet/`](windows-dotnet/) | `BuscadorPolNacCac.exe` (.NET es multiplataforma: la misma versión se prueba también en Linux/macOS) |

**28 contactos** consultados el **2026-12-10**: 20 servicios/oficinas y
8 personas de referencia **identificadas por su cargo**.

- 📍 **Dependencia principal:** Comisaría Provincial de Cáceres (Policía Nacional): Avda. Pierre de Coubertain n.º 13, 10005 Cáceres (Cáceres) — ☎ 927 626 510
- ☎ **091** Policía Nacional · **112** emergencias

> ⚠️ **Verifica siempre el dato en la fuente antes de usarlo.** La dirección y el teléfono locales proceden del [listado oficial de dependencias de la Policía Nacional](https://sede.policia.gob.es/portalCiudadano/_es/dependencias_localizador_accesible_servicios.php?tipod=1) (tipod=1), consultado el 2026-12-10. Los servicios nacionales proceden de [policia.es](https://www.policia.es/), [sede.policia.gob.es](https://sede.policia.gob.es/portalCiudadano/_es/index.php) y [denuncias.policia.es](https://denuncias.policia.es/).
> Cada fila de [`datos/contactos.csv`](datos/contactos.csv) lleva su URL de origen.
>
> 👤 **Sin nombres personales inventados:** las fuentes consultadas no
> publican el nombre de los responsables de cada oficina, así que las
> «personas de referencia» se buscan **por cargo**. Si necesitas un
> nombre concreto, pídelo en Atención al Ciudadano y podrás añadirlo tú
> mismo al CSV (ver la guía).

> ℹ️ La **Policía Nacional** es un cuerpo estatal. No la confundas con la **Policía Municipal/Local de Cáceres**, que es un servicio del ayuntamiento, distinto y con otros teléfonos.

## 🌍 Documentación por idioma / Documentation by language

| Idioma | README | Guía didáctica |
|---|---|---|
| 🇪🇸 Español | [docs/README.es.md](docs/README.es.md) | [docs/guia-didactica-es.md](docs/guia-didactica-es.md) |
| 🇬🇧 English | [docs/README.en.md](docs/README.en.md) | [docs/guia-didactica-en.md](docs/guia-didactica-en.md) |
| 🇪🇸 Euskara | [docs/README.eu.md](docs/README.eu.md) | [docs/guia-didactica-eu.md](docs/guia-didactica-eu.md) |
| 🟦 Asturianu / Bable | [docs/README.ast.md](docs/README.ast.md) | [docs/guia-didactica-ast.md](docs/guia-didactica-ast.md) |

La interfaz de ambos programas también habla los cuatro idiomas:
`--idioma es|en|eu|ast` (los datos —denominaciones y cargos oficiales—
quedan en castellano).

## ⚡ Uso rápido (30 segundos)

```bash
# Linux / Java — compilar y probar (no necesita internet ni Maven)
cd linux-java && ./compilar.sh
java -jar buscador.jar --buscar coubertain
java -jar buscador.jar --listar --tipo persona
java -jar buscador.jar                  # modo interactivo

# Windows / .NET — en PowerShell o CMD, dentro de windows-dotnet\
compilar-windows.bat                     # o: dotnet publish -c Release
publish\BuscadorPolNacCac.exe --buscar coubertain
```

Búsqueda sin acentos ni mayúsculas: `caceres`, `CACERES` y «Cáceres»
encuentran lo mismo. Ejemplos: `--buscar coubertain`, `--buscar 091`, `--buscar dni --tipo servicio`,
`--buscar jefatura --tipo persona`.

## ✅ Pruebas

```bash
./probar-todo.sh        # datos + Java + .NET (en Windows: los .bat de windows-dotnet\)
```

## 🔄 Código espejo (GitHub ⇄ GitLab)

Repositorio principal en **GitHub** (`BENDER35/paginas-amarillas-policia-nacional-caceres`) y espejo automático **bidireccional**
en **GitLab** (`BENDER_5000/paginas-amarillas-policia-nacional-caceres`):
GitHub→GitLab por GitHub Actions al empujar; GitLab→GitHub por el
trabajo de GitLab CI más un sondeo cada 10 minutos desde GitHub Actions.
Arquitectura, secretos y verificación: [docs/MIRROR.md](docs/MIRROR.md).

## 📦 Versión lista para descargar

Cada etiqueta `v*` publica un ZIP en GitHub Releases con el `.jar` de Java,
el `.exe` de Windows, los datos y la documentación en los cuatro idiomas.
Sin etiqueta también puedes descargar el proyecto con *Code → Download ZIP*.

## 📄 Licencia

MIT — úsalo, cópialo y modifícalo libremente. Las denominaciones oficiales
pertenecen a la Policía Nacional; este proyecto no está afiliado a la Policía Nacional ni al Ayuntamiento de Cáceres. Verifica el dato en la fuente antes de usarlo.

<!-- PLATAFORMAS:INICIO -->
## Plataformas: Windows · Android (APK) · Termux y espejo GitHub <-> GitLab

| Plataforma | Versión en este repo | Uso |
|---|---|---|
| Linux | Programa principal del repo (`probar-todo.sh`) | Ejecuta el programa como indica el README principal |
| Windows | `windows/paginas-amarillas-policia-nacional-caceres.cmd` / `windows/paginas-amarillas-policia-nacional-caceres.ps1`, o el proyecto .NET: `windows-dotnet/BuscadorPolNacCac/BuscadorPolNacCac.csproj` | `powershell -ExecutionPolicy Bypass -File windows\paginas-amarillas-policia-nacional-caceres.ps1 --list` · `windows\paginas-amarillas-policia-nacional-caceres.cmd` |
| Android (APK) | `android/paginas-amarillas-policia-nacional-caceres.apk` (WebView + puente a Termux) | Instala el APK y pulsa «Ejecutar en Termux» (requiere Termux de F-Droid) |
| Termux | `termux/paginas-amarillas-policia-nacional-caceres.sh` | `bash termux/paginas-amarillas-policia-nacional-caceres.sh --install` · `bash termux/paginas-amarillas-policia-nacional-caceres.sh --list` · `bash termux/paginas-amarillas-policia-nacional-caceres.sh --run 1` |

- **Espejo bidireccional automático:** GitHub: https://github.com/BENDER35/paginas-amarillas-policia-nacional-caceres · GitLab: https://gitlab.com/BENDER_5000/paginas-amarillas-policia-nacional-caceres
- GitLab → GitHub: *push mirror* nativo de GitLab (Settings → Repository → Mirroring) + respaldo `mirror-pull-gitlab.yml`.
- GitHub → GitLab: workflow `mirror-to-gitlab.yml` + `scripts/mirror.sh --to gitlab` (sin `--force`; si diverge, avisa).
- Verificar sin escribir: `bash scripts/mirror.sh --to gitlab --verify` y `bash scripts/mirror.sh --to github --verify`.
- Detalle completo y comandos de compilación: [`PLATAFORMAS.md`](PLATAFORMAS.md).
<!-- PLATAFORMAS:FIN -->
