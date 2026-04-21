# Lab 07 — Exploiting Ruby Deserialization Using a Documented Gadget Chain

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-ruby-deserialization-using-a-documented-gadget-chain  
**Categoria:** Insecure Deserialization

## Objetivo
Usar um gadget chain documentado para Ruby 2.x-3.x para executar RCE via Marshal deserialization.

## Vulnerabilidade
O cookie de sessão contém um objeto Ruby serializado via `Marshal`. Existe um gadget chain universal documentado publicamente para Ruby 2.x-3.x que permite execução de comandos arbitrários durante a desserialização, usando classes nativas do Ruby (`Gem::SpecFetcher`, `Gem::Installer`, `Net::WriteAdapter`).

## Passos para resolver
1. Faça login com `wiener:peter` e observe o cookie de sessão (objeto Marshal serializado)
2. Pesquise por "Universal Deserialisation Gadget for Ruby 2.x-3.x" por `vakzz` em `devcraft.io`
3. Copie o script Ruby do gadget chain
4. Modifique o script:
   - Altere o comando de `id` para `rm /home/carlos/morale.txt`
   - Substitua as duas últimas linhas por: `puts Base64.encode64(payload)`
5. Execute o script Ruby modificado: `ruby exploit.rb`
6. Copie o Base64 gerado
7. No Repeater, substitua o cookie de sessão pelo payload
8. URL-encode e envie

## Payload
```ruby
require 'base64'

# Gadget chain baseado em: Gem::SpecFetcher e Gem::Installer
# via Net::WriteAdapter -> execução de comandos

class Exploit
  def initialize(cmd)
    @cmd = cmd
  end
end

# [Adaptar o script completo de devcraft.io conforme documentação]
# Substituir comando "id" por "rm /home/carlos/morale.txt"
# Adicionar ao final:
# puts Base64.encode64(Marshal.dump(payload))
```

## Por que funciona
O Ruby `Marshal` serializa/desserializa objetos nativamente. Ao desserializar, o runtime Ruby reconstrói o grafo de objetos e chama métodos como `marshal_load` automaticamente. O gadget chain documentado por `vakzz` encadeia classes nativas do Ruby (`Gem::SpecFetcher`, `Gem::Installer`, `Net::WriteAdapter`) de forma que a reconstrução do objeto resulta na execução do comando especificado. Por usar apenas classes presentes em qualquer instalação Ruby padrão (via RubyGems), o gadget chain é universalmente aplicável em Ruby 2.x e 3.x.
