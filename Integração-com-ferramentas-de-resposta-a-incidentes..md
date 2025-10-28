"Integrar a API com ferramentas de resposta a incidentes é um passo estratégico para fortalecer a postura de segurança cibernética, especialmente atuamdo como Threat Hunter no Blue Team. Abaixo estão as principais formas de integração com ferramentas de resposta a incidentes (IR – Incident Response), com foco em automação, visibilidade e conformidade."

---

🛡️ Integração com Wazuh + OSSEC (SIEM + IR)

🔧 Primeiro passo:

- Monitorar os logs da API (beerstock-access.log)
- Detectar padrões suspeitos (ex: acesso repetido ao mesmo endpoint)
- Gerar alertas automáticos
- Acionar playbooks de resposta (ex: bloqueio de IP, notificação ao SOC)

🛠️ Integração:

1. Instale o agente Wazuh no servidor da API.
2. Configure o ossec.conf para monitorar o arquivo de log:
   `xml
   <localfile>
     <logformat>syslog</logformat>
     <location>/caminho/para/logs/beerstock-access.log</location>
   </localfile>

⚙️ Integração com TheHive + Cortex

🧠 Ideal para:
- Investigações forenses
- Gestão de incidentes
- Enriquecimento de dados com ferramentas como VirusTotal, Shodan, AbuseIPDB

🛠️ Como integrar:

📜 Reforço para LGPD e conformidade

- Todos os incidentes devem ser registrados com data, hora, evidência e ação tomada.
- Logs devem ser protegidos contra alteração e acessos não autorizados.
- Incidentes envolvendo dados pessoais devem ser reportados conforme exigência da ANPD.

 Simular um incidente para testar a integração

Script Java: Simulação de ataque de força bruta:

import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.concurrent.TimeUnit;

public class BeerStockAttackSimulator {

    private static final String API_URL = "http://localhost:8080/api/v1/beers/%d/increment?quantity=%d";
    private static final int TOTAL_REQUESTS = 20;
    private static final int DELAY_MS = 500; // meio segundo entre requisições

    public static void main(String[] args) {
        System.out.println("Iniciando simulação de ataque de força bruta...");

        for (int i = 1; i <= TOTAL_REQUESTS; i++) {
            int beerId = i % 5 + 1; // alterna entre IDs 1 a 5
            int quantity = 999;

            try {
                String endpoint = String.format(API_URL, beerId, quantity);
                URL url = new URL(endpoint);
                HttpURLConnection connection = (HttpURLConnection) url.openConnection();
                connection.setRequestMethod("PATCH");
                connection.setDoOutput(true);
                connection.setRequestProperty("Content-Type", "application/json");

                // Corpo vazio, pois o incremento é feito via query param
                OutputStream os = connection.getOutputStream();
                os.write("{}".getBytes());
                os.flush();
                os.close();

                int responseCode = connection.getResponseCode();
                System.out.printf("Requisição %d → ID: %d | Status: %d%n", i, beerId, responseCode);

                connection.disconnect();
                TimeUnit.MILLISECONDS.sleep(DELAY_MS);

            } catch (Exception e) {
                System.err.println("Erro na requisição: " + e.getMessage());
            }
        }

        System.out.println("Simulação concluída.");
    }
}