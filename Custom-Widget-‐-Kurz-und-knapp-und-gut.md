## Custom Widget Integration (Frontend & Backend)

Um das Uppy Custom Widget an einem beliebigen Feld im Frontend oder Backend zu verwenden, musst du die entsprechenden Assets einbinden und das HTML-Markup korrekt setzen.

### 1. Assets einbinden

Stelle sicher, dass die Uppy CSS- und JavaScript-Dateien in deinem Template oder Modul geladen werden. Am besten bindest du CSS im `<head>` und JavaScript am Ende des `<body>` ein:

```php
<?php
$uppy = rex_addon::get('uppy');

// CSS Bundle (im <head> Bereich)
echo '<link rel="stylesheet" href="'. $uppy->getAssetsUrl('dist/uppy-frontend-bundle.css') .'">';

// JS Bundle (am Ende des <body> Bereichs, vor schließendem </body>-Tag)
echo '<script src="'. $uppy->getAssetsUrl('dist/uppy-custom-widget-bundle.js') .'"></script>';
?>
```

### 2. HTML Markup erstellen

Du benötigst ein `input type="hidden"`-Feld mit der CSS-Klasse `uppy-upload-widget`. Dieses Feld wird vom JavaScript automatisch erkannt und in das Uppy Custom Widget umgewandelt.

**Frontend & Backend Nutzung:**

```html
<div class="form-group">
    <label class="control-label" for="my-custom-upload-field">Mein Upload-Feld</label>
    <input
        type="hidden"
        id="my-custom-upload-field"
        name="my_upload_field"
        value="" <!-- Hier werden die hochgeladenen Dateinamen gespeichert (kommagetrennt) -->
        class="uppy-upload-widget"
        data-category-id="1"               <!-- Optional: Ziel-Kategorie im Mediapool (Default: 0) -->
        data-max-files="5"                 <!-- Optional: Max. Anzahl Dateien (Default: 10) -->
        data-max-filesize="10"             <!-- Optional: Max. Dateigröße in MB (Default: 200) -->
        data-allowed-types="image/*,application/pdf" <!-- Optional: Erlaubte Dateitypen (Default: *) -->
        data-enable-webcam="false"         <!-- Optional: Webcam aktivieren (true/false, Default: false) -->
        data-enable-image-editor="true"    <!-- Optional: Image Editor aktivieren (true/false, Default: false) -->
        data-allow-mediapool="true"        <!-- Optional: Medienpool-Auswahl Button (true/false, Default: false) -->
        data-enable-sorting="true"         <!-- Optional: Sortierung der Dateien erlauben (true/false, Default: true) -->
        data-upload-dir=""                 <!-- Optional: Ziel-Ordner im Dateisystem (relativ zum Root, deaktiviert Mediapool-Upload) -->
        data-uppy-opener-field=""          <!-- Optional: Nur wenn das Widget als Popup aus einem anderen Feld geöffnet wird (z.B. YForm/MForm) -->
        data-api-token="DEIN_API_TOKEN"    <!-- Wichtig im Frontend: Dein generiertes API-Token hier einfügen -->
        data-uppy-signature="DEINE_SIGNATUR" <!-- Wichtig im Frontend: Signatur für sichere Parameter (siehe unten) -->
    />
    <p class="help-block">Laden Sie hier Ihre Dateien hoch.</p>
</div>
```

### 3. Authentifizierung (wichtig im Frontend)

Wenn du das Widget im Frontend verwendest, musst du sicherstellen, dass der Upload autorisiert ist. Das AddOn prüft standardmäßig:

1.  **Backend-Login**: Wenn ein REDAXO-Backend-User eingeloggt ist, ist der Upload automatisch erlaubt.
2.  **YCom-Login**: Wenn das YCom-AddOn installiert und ein User eingeloggt ist, ist der Upload ebenfalls erlaubt.
3.  **API-Token (Session-basiert)**: Für öffentliche Frontend-Formulare ohne Login solltest du den `api_token` aus den Uppy-Einstellungen einmalig in die PHP-Session schreiben. Das Tool wird diesen dann automatisch mit den Uploads senden:

    ```php
    <?php
    if (!rex::isBackend()) { // Nur im Frontend ausführen
        rex_set_session('uppy_token', rex_config::get('uppy', 'api_token'));
    }
    ?>
    ```
    Stelle zudem sicher, dass du den Token auch im `data-api-token` Attribut des Input-Feldes hinterlegst (siehe HTML-Beispiel oben).

### 4. Sicherheit & Signaturen (wichtig im Frontend bei sensitiven Parametern)

Wenn du Parameter wie `data-allowed-types`, `data-max-filesize` oder `data-upload-dir` im Frontend direkt setzen möchtest, solltest du diese gegen Manipulationen absichern. Das geht mit einer **Signatur**:

1.  **Signatur serverseitig erstellen (in deinem PHP-Code)**:

    ```php
    use FriendsOfRedaxo\Uppy\Signature;

    $params_to_sign = [
        'category_id' => 1,
        'allowed_types' => 'image/*',
        'max_filesize' => 10, // MB!
        'upload_dir' => 'media/protected_uploads/'
    ];

    $signature = Signature::create($params_to_sign);
    ```

2.  **Signatur und Parameter im HTML übergeben**:

    ```html
    <input
        type="hidden"
        class="uppy-upload-widget"
        name="my_upload_field"
        value=""
        data-category-id="1"
        data-max-filesize="10"
        data-allowed-types="image/*"
        data-upload-dir="media/protected_uploads/"
        data-uppy-signature="<?= htmlspecialchars($signature) ?>"
        data-api-token="DEIN_API_TOKEN"
        />
    ```
    Der Server wird dann prüfen, ob die in den `data-`Attributen angegebenen Werte mit der Signatur übereinstimmen. Bei Abweichungen wird der Upload abgelehnt.