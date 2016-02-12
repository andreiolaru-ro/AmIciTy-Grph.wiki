## :zap: Sticky: Goals disertație

* full integration of CG-Edit with the tATAmI platform -- controls to open various parts of the the visualizer (CG, patterns, matches), two-way real-time update, other features that make it a usable manner to manage the agents' KB
* performance evaluation of graph matching, qualitative evaluation of the usefulness of CGEdit in managing the agents' KB
 * development and implementation of testing scenarios (stress testing)
* ideally: Android deployment (together with Cosmin Mihai)

* Thesis will contain:
 * an introduction into tATAmI and how we want it to be a competitive agent deployment platform
 * a comprehensive state of the art in the field of software agent KB management, in various MAS development/deployment platforms -> how it is done, what difficulties there are, how it can be visualized in real-time
 * a detailed description of the pre-existing implementation of graphs, the graph matching tools, and the way in which tATAmI manages agents' knowledge (diagrams, examples, etc)
 * a detailed description of the structure and implementation of CGEdit and how it is integrated in tATAmI
 * many graphs and tables demonstrating the performance of the implementation, ideally with something to compare against
 * a chapter describing how context patterns may be learned (activity done in semester 2 of first year).

* It is a Research subject because it advances the field of MAS engineering by providing tATAmI with a means to efficiently and effectively visualizing and managing the agents' knowledge.


## Target & Goals master research (II)

* integrate application into tATAmI
 * from the interface of a tATAmI agent, I can open a window to view the agent's graphs, patterns, matches, and edit the graph and patterns
* integrate changes / improve the Graphs library
 * integrate this into tATAmI as the CognitiveComponent
  * some implementation already exists in [tATAmI-2/master](https://github.com/tATAmI-Project/tATAmI-PC/tree/tATAmI-2/master) in the package `core.agent.kb` (for a working version of the code, see [this branch](https://github.com/tATAmI-Project/tATAmI-PC/tree/tATAmI-3A/emma)
  

## Target & Goals cercetare master

* aplicație
 * editor:
  * integrare în alte aplicații (modularizare)
  * selecție semi-inteligentă a subgrafului vizualizat
 * portare pe Android
 * integrare cu tATAmI

* teoretic -- învățare
 * învățarea patter-nurilor / timelines / obținere grafuri din activitatea utilizatorului
 * din datasets * scenarii de utilizare [realiste] mai mari

* teoretic -- reprezentare * timelines * abstractizare de pattern ca un singur nod ** reprezentare textuală ** reprezentare grafică

## Meetings

### Meeting 20.11.14

#### Target cercetare semestrul 1 

* OK rezolvat varii buguri
* highlighting edges + vertices în CG la selectare match
* OK rezolvat probleme JRE -> împreună
* la selectare match, switching între prezentare în layoutul grafului sau în layoutul pattern-ului * + highlight missing part
* OK slider pentru k
* OK încarcare pachet / 'bibliotecă' grafuri * o bibliotecă este un graf de forma <code>[library (-graph-> nume-fișier-graph) (-pattern-> nume-fișier-pattern1) ...]</code>
* utilizare descriere grafuri: * o descriere este atașată unui graf și poate conține (dacă graful este un pattern) semne de întrebare cu index (i.e. ?#2). La afișarea descrierii unui match, se vor înlocui semnele de întrebare cu eticheta nodului corespunzător din graf. * E.g. Patternul <code>[?#1 has CPU ?#3 | ?#1 (-isa-> ?#2 -isa-> Machine) -has-> ?#3 -isa-> CPU]</code>, va fi afișat ca '?#1 has CPU ?#3'; un match al acestui pattern, unde ?#1 este legat la nodul 'M1', va fi afișat ca 'M1 has CPU ?#3' * în viitor, nodurile necunoscute ar putea avea și un nume. E.g. ?#2 are numele 'Who?'. Acest nume poate fi dat muchiei care leagă nodul match-ului de pattern cu nodul care a fost matchuit.

### Meeting 06.05.14

*TODOs * concentrare pe interfață * others ** pentru fișiere comune (cu atenție că importer va suprascrie fără atenționare): [1] *** de văzut utilizare proprietate derived din Eclipse pentru evitarea editării fișierelor acolo unde trebuie doar să ajungă copiate ** de încercat cu două entries de JRE (pentru PC: org.eclipse.jdt.launching.JRE_CONTAINER/org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType/jre6)

[1] exemplu din alt proiect, script de pus în proiectul Android<pre>
<project default="import">
	<!-- the directory where the project is, relative to the parent of the current 
		project -->
	<property name="import-directory" value="." />

	<target name="tATAmI-PC">
		<delete includeEmptyDirs="true">
			<fileset dir="src-core/" includes="**/*" />
		</delete>
		<copy todir="src-core/">
			<!-- please do not abuse the excludes atribute; normally it should be 
				empty -->
			<fileset dir="../${import-directory}/tATAmI-PC/src" includes="
				tatami/core/,
				"
				excludes="
				**/Claim*Goal.java,
				tatami/core/agent/claim/parser/Parser*,
				tatami/core/agent/claim/parser/Yylex.*,
				tatami/core/agent/claim/parser/*.y,
				tatami/core/agent/claim/parser/*.sh,
				" />
		</copy>
	</target>

	<target name="import" depends="tATAmI-PC" />
</project>
</pre>

### Meeting 25.03.14
* TODOs * 2 proiecte în repository: -PC și -Android * pachete comune în cele două proiecte (sau 3 proiecte c unul fiind partea comună) * nume pachete: amicity.graphs .pc/.android/.core(common) * main ** integrare net.xqhs.graphs ** independență de swing / portare pe Android / renderer pe Android * interfață ** graf directed (net.xqhs.graphs oricum este directed) ** muchiile să fie directed by default ** editare etichete de muchii "in-line" ** cancel nu generează vertex ** editare etichete prin click ** control compatibil cu modul de lucru pe touchscreen

next meeting: marți 1 aprilie 11.55

### Progress update 25.03.14
* Done so far * Aplicație inițială PC pentru afișare grafuri (fără net.xqhs) * Layout static + adăugare de noduri și edges * Android: hello world app.

### Meeting 04.03.14

* TODOs * Aplicație inițială pentru afișare de grafuri/subgrafuri (net.xqhs.Graphs.graph.Graph) * Layout graph din Jung (ca layout inițial pentru noduri) * Desenare cu etichete în nod, respective pe edge (în cel mai mare spațiu dintre două intersecții) ** pe PC (Java FX) ** pe Android * (mai târziu) manipulare noduri cu drag simplu (click stânga) (nu hold&drag) * status pe '''13 martie'''

## Target Diplomă

* '''Titlu:''' Using context graphs to help users in their daily activities

Una din inițiativele de cercetare ale laboratorului AIMAS din cadrul Facultății de Automatică și Calculatoare este reprezentarea contextului unui utilizator folosind grafuri și detectarea stării unui utilizator prin matching de grafuri. Tema proiectului este dezvoltarea unei aplicații care permite unui utilizator editarea grafului său de context și care, pe baza unor grafuri de context pre­existente, detectează situația curentă și propune acțiunea potrivită. Aplicația va avea o versiune pentru PC și o versiune pentru o platformă mobilă (Android).

## Resurse

1. articol SCPE 2010
1. slides IsAmI 2011 (conținut asemănător cu SCPE 2010)
1. articol MONET 2012 (mai ales secțiunea 4.3)
1. articol SYNASC 2013
1. slides SYNASC 2013

Intervale meetings: joi: &lt; 14:00; &gt; 16:00; luni: &lt; 14:00; &gt; 16:00; marți: &gt; 10; miercuri: &gt; 14