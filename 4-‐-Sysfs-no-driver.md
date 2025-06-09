### 1. **O que é o `sysfs`?**

O `sysfs` é um sistema de arquivos virtual no Linux que permite que o kernel exponha informações de dispositivos e suas configurações para o userspace. Ele é montado geralmente em `/sys` e permite interação com dispositivos e drivers através de arquivos. Esses arquivos podem ser lidos e escritos como arquivos normais, o que facilita a comunicação entre espaço do usuário e espaço do kernel.

---

### 2. Descreva os atributos da struct kobj_attribute

É uma `struct` usada para criar arquivos no `sysfs` (como `/sys/kernel/smartlamp/led`) e definir o que acontece quando eles são lidos ou escritos.

---

### `struct kobj_attribute` tem 3 campos:

1. **`attr`**

   * Define o **nome** e as **permissões** do arquivo na pasta `/sys/`.
   * Exemplo: cria um arquivo chamado `led` com permissões de leitura e escrita.

2. **`show`**

   * Função chamada quando o arquivo é **lido** (`cat /sys/.../led`).
   * Deve escrever uma resposta e retornar o número de bytes escritos.

3. **`store`**

   * Função chamada quando o arquivo é **escrito** (`echo 1 > /sys/.../led`).
   * Recebe o que foi escrito e retorna quantos bytes foram processados.

---

### Exemplo:

```c
static struct kobj_attribute led_attribute =
    __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);
```

* Cria um arquivo chamado `led` em `/sys/.../`
* Permite leitura por qualquer usuário e escrita só pelo dono.
* Usa as funções `attr_show` e `attr_store` para ler e escrever.

---

### 3. Liste os seus 4 atributos e explique as suas funções

### 3.1. `led_attribute`

```c
static struct kobj_attribute led_attribute = __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);
```

* **Nome do atributo:** `"led"`
* **Permissões:** `S_IRUGO | S_IWUSR`

  * `S_IRUGO`: Permite leitura para todos os usuários (user, group, others).
  * `S_IWUSR`: Permite escrita apenas para o dono (usuário root no caso do kernel).
* **Função de leitura:** `attr_show`

  * Executada quando o usuário lê o arquivo `/sys/kernel/smartlamp/led`.
* **Função de escrita:** `attr_store`

  * Executada quando o usuário escreve no arquivo `/sys/kernel/smartlamp/led`.

---

### 3.2. `ldr_attribute`

```c
static struct kobj_attribute ldr_attribute = __ATTR(ldr, S_IRUGO | S_IWUSR, attr_show, attr_store);
```

* **Nome do atributo:** `"ldr"`
* **Permissões:** `S_IRUGO | S_IWUSR`

  * Mesmo significado que o anterior.
* **Função de leitura:** `attr_show`

  * Executada quando o usuário lê o arquivo `/sys/kernel/smartlamp/ldr`.
* **Função de escrita:** `attr_store`

  * Executada quando o usuário escreve no arquivo `/sys/kernel/smartlamp/ldr`.


---

### 4. **Integrantes e Contribuições**

* **Julio Cesar**

  * Responsável pela **proposta inicial** das funções `usb_read_serial()` e `attr_show()` para leitura do LDR
  * Documentação da Solução na aba Wiki do repositório.

* **Amon Menezes**

  * Ajudou na **integração** da solução ao código existente
  * Contribuiu com a **resolução de bugs** na versão final do código
