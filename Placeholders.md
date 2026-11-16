Les deux placeholders nécessitent PlaceholderAPI. Sans lui, ils ne sont simplement pas chargés.

## %Abyssus_Char_{phrase}%

Renvoie la largeur de `{phrase}` en pixels : la somme de la largeur de chaque caractère. Avec la config par défaut, `%Abyssus_Char_⤠ Fléau du Passée ⤟%` renvoie `96`.

Les largeurs se règlent dans `char/config.yml`. Un seul caractère par ligne. Les caractères spéciaux du YAML (`#`, `:`, `-`, `%`...) se mettent entre guillemets. Une entrée invalide est ignorée et signalée dans la console.

```yaml
enabled: true
DefaultChar: 5      # largeur d'un caractère non répertorié
Char:
  11:               # X = nombre de pixels
    - ⤟             # Y = caractère(s) qui font X pixels
  3:
    - " "           # entre guillemets : ce qu'il y a dedans (ici l'espace)
```

`enabled: false` arrête la résolution du placeholder. `/abyssus reload` relit le fichier.

## %nbt_...%

```text
%nbt_<block|entity|storage>:<id>:<path>[:<separator>][:interpret]%
```

Lit une valeur NBT d'un bloc, d'une entité ou d'un storage. La syntaxe est la même que celle du tag MiniMessage `<nbt:...>`.
