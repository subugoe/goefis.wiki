<p>
  <ac:structured-macro ac:macro-id="e98eb3f3-23a5-4d28-8dd0-6fec6e239c8a" ac:name="toc" ac:schema-version="1"/>
</p>
<hr/>
<h1>Nutzerverwaltung</h1>
<p>Die <strong>fett</strong> dargestellten Nutzer-Rollen sind in unserem System notwendig.</p>
<table>
  <tbody>
    <tr>
      <th>Nutzer</th>
      <th>Beschreibung</th>
      <th>Pub-Bielefeld</th>
      <th>GoeFIS Göttingen</th>
    </tr>
    <tr>
      <td>
        <strong>super_admin</strong>
      </td>
      <td>Admin mit allen Rechten</td>
      <td>
        <p class="p1">Mitarbeiterinnen aus dem "Support-Team</p>
        <p class="p1">Publikationsdienste" und wir Entickler</p>
      </td>
      <td>Projektteam und dann müssen wir mal schauen, wie der Dienst weiter an der SUB betrieben wird. Sicher KollegInnen aus EPU.</td>
    </tr>
    <tr>
      <td>
        <strong>user</strong>
      </td>
      <td>Autorinnen und Autoren der Uni Göttingen (LogIn über LDAP)</td>
      <td>
        <span>Autorinnen und Autoren der Uni </span>
      </td>
      <td>
        <span>Autorinnen und Autoren der Uni </span>
      </td>
    </tr>
    <tr>
      <td>data_manager</td>
      <td>Verwaltung von Forschungsdaten einer Fakultät/Einrichtung</td>
      <td>wird genutzt</td>
      <td>nicht notwendig</td>
    </tr>
    <tr>
      <td colspan="1">award_admin</td>
      <td colspan="1">Admin für die Verwaltung von Awards</td>
      <td colspan="1">wird genutzt</td>
      <td colspan="1">nicht notwendig</td>
    </tr>
    <tr>
      <td colspan="1">project_reviewer</td>
      <td colspan="1">
        <p class="p1">
          <span class="s1">Rolle ist für die Verwaltung von *Publikationen*, die mit einem </span>bestimmten Projekt verknüpft sind.</p>
      </td>
      <td colspan="1">wird genutzt</td>
      <td colspan="1">nicht notwendig, diese Zuordnung erfolgt über die FACTScience Daten</td>
    </tr>
    <tr>
      <td colspan="1">
        <strong>reviewer</strong>
      </td>
      <td colspan="1">
        <p class="p1">
          <span class="s1">Rolle zum Verwalten von allen Publikationen einer </span>Fakultät/Einrichtung</p>
      </td>
      <td colspan="1">
        <span>wird genutzt</span>
      </td>
      <td colspan="1">Bei uns sind das die Fakultätsreferenten.</td>
    </tr>
    <tr>
      <td colspan="1">
        <strong>delegate</strong>
      </td>
      <td colspan="1">Rolle zum Bearbeiten von Publikationen Dritter</td>
      <td colspan="1">
        <p class="p1">
          <span class="s1">ja, der Use Case ist folgender: eine Sekretärin verwaltet die </span>Publikationen einer einzelnen Person. Dazu wird in dem Bereich "Manage Accounts" die ID des Forschenden im Datensatz der Sekretärin im Feld delegate eingetragen.</p>
      </td>
      <td colspan="1">
        <p>Bei uns die sind das die FACT-Beauftragte.</p>
      </td>
    </tr>
  </tbody>
</table>
<p>Siehe dazu auch <span>Jira: </span>
  <a class="external-link" href="https://pm.sub.uni-goettingen.de/browse/GOEFIS-62" rel="nofollow">GOEFIS-62</a>
</p>
<h1>Wokflow Dateneingabe/Datenvalidierung</h1>
<h2 class="p1">Dateneingabe Autor:</h2>
<ul>
  <li class="p1">
    <strong>Nutzer</strong> loggt sich mit seiner Uni-Kennung in das System ein </li>
  <li class="p1">Er kann neue Publikationen hinzufügen</li>
  <li class="p1">Sie sind entweder mit dem Status "public" (für jeden sichtbar) oder mit dem Status "private" (nur für den Autor im Backend sichtbar) markiert.</li>
</ul>
<h2 class="p1">Automatischer Datenimport:</h2>
<ul>
  <li class="p1">
    <strong>Redaktionsteam</strong> (super_admin) loggt sich in das System ein und gibt neuen Publikationen, die aus externen Datenbanken bereitgestellt werden, eine Zuordnung der Personen und Einrichtungen (der Status wird auf private gesetzt)</li>
  <li class="p1">
    <strong>Nutzer</strong> loggt sich mit seiner Uni-Kennung in das System ein </li>
  <li class="p1">Er bekommt eine Liste mit seinen Publikationen. </li>
  <li class="p1">Sie sind entweder mit dem Status "public" (für jeden sichtbar), mit dem Status "private" (nur für den Autor im Backend sichtbar) markiert.</li>
  <li class="p1">Neue Publikationen (vom Redaktionsteam bearbeitet sind mit dem Status "private" versehen)</li>
  <li class="p1">Der Nutzer kann die Publikationen zurückziehen (Status return). Ein Löschen sollte aus Gründen der persistens nicht möglich sein.</li>
</ul>
<h1 class="p1">Status in LibreCat</h1>
<p>Die <strong>fett</strong> dargestellten Status sind in unserem System notwendig.</p>
<table>
  <tbody>
    <tr>
      <th>Status</th>
      <th>Beschreibung</th>
      <th>Pub Bielefeld</th>
      <th>GoeFIS Göttingen</th>
    </tr>
    <tr>
      <td>
        <strong>new</strong>
      </td>
      <td> </td>
      <td>
        <p class="p1">wir benutzen "new" um unseren Admins neue Importe anzuzeigen. Nachdem der Record einmal bearbeitet wurde wird der Status zu private geändert.</p>
      </td>
      <td> </td>
    </tr>
    <tr>
      <td>submitted</td>
      <td> </td>
      <td>
        <p class="p1">bei uns wird dies nur für Forschungsdaten benutzt. Wenn der user "submitted" klickt, schaut jemand aus der Bibliothek drauf. Dann wird der Record public gestellt.</p>
      </td>
      <td>nicht notwendig</td>
    </tr>
    <tr>
      <td>
        <strong>public</strong>
      </td>
      <td>für jeden sichtbar</td>
      <td> </td>
      <td> </td>
    </tr>
    <tr>
      <td colspan="1">
        <strong>returned</strong>
      </td>
      <td colspan="1"> </td>
      <td colspan="1">
        <p class="p1">Records, die mal früher public waren. Auch notwendig um die Records in der OAI-Schnittstelle dann als deleted auszugeben (bei deleting strategy: persistent).</p>
      </td>
      <td colspan="1"> </td>
    </tr>
    <tr>
      <td colspan="1">
        <strong>private</strong>
      </td>
      <td colspan="1">nur für den Autor im Backend sichtbar</td>
      <td colspan="1"> </td>
      <td colspan="1"> </td>
    </tr>
  </tbody>
</table>
<p>Siehe dazu auch <span>Jira: </span>
  <a class="external-link" href="https://pm.sub.uni-goettingen.de/browse/GOEFIS-98" rel="nofollow">GOEFIS-98</a>
</p>
<p> </p>
<p class="p1"> </p>
