# TP4 — Modélisation de Processus OS en Rust

## Objectifs
- Modéliser des processus et leurs états avec `struct` et `enum`.
- Implémenter un gestionnaire de processus simplifié.
- Utiliser `Option` et `Result` pour la gestion des erreurs.

## À implémenter
- Enums : `EtatProcessus`, `Priorité`
- Structs : `Processus`, `GestionnaireProcessus`
- Méthodes : création, recherche, changement d'état, suppression, résumé, etc.

## Exemple d'utilisation
```rust
fn main() {
    let mut gp = GestionnaireProcessus::nouveau();
    let init = gp.créer_processus("init".to_string(), Priorité::Haute, 1024, None);
    let bash = gp.créer_processus("bash".to_string(), Priorité::Normale, 4096, Some(init));
    gp.changer_état(bash, EtatProcessus::EnExécution { cpu_id: 0 }).unwrap();
    gp.afficher_résumé();
    match gp.tuer_processus(bash) {
        Ok(code) => println!("Processus {} terminé avec code {}", bash, code),
        Err(e) => eprintln!("Erreur : {}", e),
    }
    gp.afficher_résumé();
}
```

## Compilation et exécution
- Compilez avec :
```
cargo build
```
- Exécutez avec :
```
cargo run
```

## Conseils
- Utilisez `cargo test` pour vérifier vos méthodes.
- Consultez la documentation sur [Enums](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html) et [Pattern Matching](https://doc.rust-lang.org/book/ch06-02-match.html).
