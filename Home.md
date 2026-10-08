Welcome to the bnd wiki!
### Bndtools: veraltete Classpaths nach Änderungen an Repository-Indizes


**Der Fix stellt sicher, dass Änderungen an zentralen Repository-Indizes bereits vor der Java-Kompilierung in den Projekt-Classpaths berücksichtigt werden.** Betroffen sind insbesondere Branchwechsel, bei denen sich Maven-Abhängigkeiten in Dateien unter `cnf/ext` ändern, ohne dass die `bnd.bnd`-Datei jedes betroffenen Projekts geändert wird.


**Ursache:** `Workspace.refresh()` erneuert den Workspace- und Plugin-Zustand. Die Invalidierung vorbereiteter Projektpfade erfolgt jedoch normalerweise nur, wenn dabei auch eine Änderung der eingelesenen bnd-Properties erkannt wird. Repository-Indizes wie `.maven`-Dateien sind nicht automatisch solche Properties-Dateien. Bei einer reinen Indexänderung konnte der Workspace deshalb bereits neue Repository-Daten haben, während `Project.getBuildpath()` beziehungsweise der Classpath-Snapshot weiterhin die zuvor vorbereiteten Abhängigkeiten lieferte. Auch ein anschließendes `project.refresh()` half nicht, solange dessen Properties unverändert waren.


Der bisherige `CnfWatcher` markierte die Projekte zwar für einen Bnd-Rebuild als „dirty“, invalidierte ihre vorbereiteten Pfade aber nicht ausdrücklich. Da im Eclipse-Projekt der Java-Builder vor dem Bnd-Builder läuft, kam die Korrektur zu spät: Erst der Bnd-Builder rief `setChanged()` und `prepare()` auf, entdeckte den geänderten Classpath und verschob die Paketierung bis zur nächsten Java-Kompilierung. Abhängige Projekte konnten währenddessen bereits gebaut worden sein. Die später fertiggestellten Dependency-JARs konnten anschließend weitere Kompilierungen und Paketierungen auslösen.


**Änderung:** Der cnf-Refresh führt nun unter einem gemeinsamen Workspace-Write-Lock drei Schritte aus: den Workspace aktualisieren, die Eclipse-Rebuild-Policy anwenden und für sämtliche aktuell vorhandenen Projekte `Project.setChanged()` aufrufen. Dadurch wird der vorbereitete Pfadzustand invalidiert, bevor ein anderer Workspace-Leser darauf zugreifen kann. Die nächsten Classpath-Berechnungen können somit die neuen Repository-Abhängigkeiten auflösen, ohne erst auf den nachfolgenden Bnd-Builder angewiesen zu sein. Anschließend werden diese Projekte wie bisher für den Bundle-Rebuild vorgemerkt.


Der Fix serialisiert **nicht** sämtliche Builds. Der Write-Lock umfasst den zentralen Refresh und die Invalidierung; die normale Classpath-Berechnung und parallele Bundle-Builds behalten ihre bisherigen Locking-Verfahren. Die Builder-Reihenfolge und die `.classpath`-Dateien bleiben unverändert. API-basierte Rebuild-Erkennung, Digest-Berechnung und Timestamp-Behandlung werden nicht abgeschaltet oder verändert. Der zuvor implementierte Snapshot-Schutz gegen die Classpath-`ConcurrentModificationException` bleibt ebenfalls erhalten.


**Nachweis und Grenze:** Ein Regressionstest mit einem temporären Workspace und einem kontrollierbaren Repository reproduziert den alten Zustand: Trotz Workspace- und Projekt-Refresh bleibt die alte Dependency im vorbereiteten Classpath. Nach dem korrigierten cnf-Refresh sehen beide geprüften Projekte die neue Dependency. Zusätzlich wird die Weitergabe eines Konfigurationsfehlers geprüft. Alle 36 Builder-Tests und die drei vorhandenen Rebuild-Policy-Tests bestehen. Das neue lokale P2-Update enthält den Builder **7.5.0.202610081421-SNAPSHOT**. Der Fix beseitigt den reproduzierten verspäteten Invalidierungsschritt; ob damit alle beobachteten Mehrfach-Builds entfallen, muss der erneute Eclipse-Branchwechsel-Test zeigen. Echte Dependency- oder API-Änderungen dürfen weiterhin notwendige Folgebuilds auslösen.