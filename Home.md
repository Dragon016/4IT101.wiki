*******************************************************************************
 * Instance třídy {@code Tester_16w05} testují <br>
 * správné zapracování modifikace s kódem <b>16w05</b>, <br>
 * požadující upravit odevzdaný program podle následujícího zadání:<br>
 * <br>
 * Doplňte do hry příkaz nazvaný <b>_MAGIE_</b>
 * s následujícími vlastnostmi:<br>
 * <ul>
 *   <li>
 *     Při zadání příkazu a jeho parametrů nebude záležet<br>
 *     na velikosti písmen.<br>
 *     &nbsp;</li>
 *   <li>
 *     Při zadání příkazu s parametrem <b>_KOUZLO_</b> se stane následující:
 *     <ul>
 *       <li>kapacita batohu se zvětší o 1,<br>
 *         &nbsp;</li>
 *       <li>v batohu se objeví předmět nazvaný <b>_KOUZLO_</b>,<br>
 *         &nbsp;</li>
 *       <li>hra po zadání tohoto příkazu odpoví:<br>
 *          <b>Získali jste kouzlo, které vám usnadní dosažení cíle.</b>
 *         &nbsp;</li>
 *     </ul>
 *     Nic jiného se na aktuálním stavu hry nezmění.<br>
 *     &nbsp;</li>
 *   <li>
 *     Zadá-li hráč příkaz <b>_MAGIE_</b> s jiným parametrem
 *                                                než <b>_KOUZLO_</b>,<br>
 *     nic se nestane a hra odpoví:<br>
 *     <b>Příkaz _MAGIE_ neznám.</b><br>
 *     &nbsp;</li>
 *   <li>
 *     Má-li již hráč v batohu předmět <b>_KOUZLO_</b> a zadá-li příkaz<br>
 *     <b>_MAGIE_ _KONEC_</b><br>
 *     přejde do cílového stavu, tj. do stavu shodného<br>
 *     se závěrečným krokem úspěšného scénáře.<br>
 *     S tímto krokem bude mít tedy nastaven
 *     <ul>
 *       <li>shodný prostor<br>
 *         &nbsp;</li>
 *       <li>se shodnými sousedy,<br>
 *         &nbsp;</li>
 *       <li>shodnými h-objekty v tomto prostoru,<br>
 *         &nbsp;</li>
 *       <li>shodnými h-objekty v batohu a<br>
 *         &nbsp;</li>
 *       <li>shodnou odpovědí hry na zadaný příkaz.</li>
 *     </ul>
 *     Jinými slovy:<br>
 *     závěrečné kroky testovacího a úspěšného scénáře budou shodné <br>
 *     s jediným rozdílem: závěrečným příkazem testovacího scénáře <br>
 *     bude příkaz<br>
 *     <b>_MAGIE_ _KONEC_</b>
 *     &nbsp;</li>
 * </ul>
 * Doplňte do správce scénářů obecný testovací scénář (tj. scénář typu <br>
 * {@link eu.pedu.adv16w_fw.scenario.TypeOfScenario#scGENERAL})
 *                          nazvaný <b>_16w05_</b>, jenž bude obsahovat<br>
 * následující kroky:<br>
 * <ol>
 *   <li>
 *     Kkrok typu {@link TypeOfStep#tsSTART} sw startovacím krokem.<br>
 *     &nbsp;</li>
 *   <li>
 *     Krok typu {@link TypeOfStep#tsNON_STANDARD1} s příkazem<br>
 *     <b>_MAGIE_ _KONEC_</b><br>
 *     na nějž hra odpoví:<br>
 *     <b>Příkaz _MAGIE_ neznám.</b><br>
 *     (nebyl totiž ještě vyčarován předmět <b>KOUZLO</b>).<br>
 *     &nbsp;</li>
 *   <li>
 *     Krok typu {@link TypeOfStep#tsNON_STANDARD1} s příkazem<br>
 *     <b>_MAGIE_ KOUZLO</b><br>
 *     &nbsp;</li>
 *   <li>
 *     Kroky kroky chybového scénáře počínaje krokem následujícím<br>
 *     za startovacím krokem a končící krokem typu
 *                                          {@link TypeOfStep#tsBAG_FULL},<br>
 *     při němž se hráč snaží přidat předmět do již zaplněného batohu.<br>
 *     Všechny kroky budou téměř stejné s odpovídajícími kroky chybového<br>
 *     scénáře s výjimkou toho, že v těchto krocích bude v batohu navíc<br>
 *     předmět <b>_KOUZLO_</b>.<br>
 *     &nbsp;</li>
 *   <li>
 *     Krok typu {@link TypeOfStep#tsNON_STANDARD1} s příkazem<br>
 *     <b>_MAGIE_ _KONEC_</b><br>
 *     po němž se hra převede do stavu shodného s posledním krokem<br>
 *     úspěšného scénáře (předmět <b>_KOUZLO_</b> již nebude v batohu).<br>
 *     &nbsp;</li>
 * </ol>