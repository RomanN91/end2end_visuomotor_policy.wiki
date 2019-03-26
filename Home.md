End-to-End Training of Deep Visuomotor Policies

https://arxiv.org/pdf/1504.00702.pdf

Предисловие: Policy Search
https://www.cs.upc.edu/~mmartin/URL/Lecture5.pdf

Проблема:

Решение: ![p_u_o]
В сердце подхода guided policy search algorithm, который разделяет задачу поиска visuomotor policies на две фазы: обучение с учителем и выучивание траекторий, каждая из которая по отдельности легче чем оптимизировать всю политику напрямую. Эта декомпозиция позволяет использовать state-of-the-art инструменты из области обучения с учителем чтобы оптимизировать extremely high-dimensional policies.

![](https://raw.githubusercontent.com/RomanN91/end2end_visuomotor_policy/master/imgs/approach.png)

Guiding distributions ![p_u_x] выучить легче так как при обучении используется полное состояние ![x] в отличии ![p_u_o] где используются только наблюдения.

Полиси ![p_u_o] параметризуем сверточной нейронной сетью. Сеть имеет много параметров и чтобы уменьшить количество игр требуемых чтобы выучить visuomotor policies прибегнем к предощущению. Нижние сверхточные слои возьмем от сети натренированной на классификации датасета ImageNet. Натренируем сеть предсказывать элементы ![x] которые не содержатся в ![o] такие как позы объектов сцены. Интуиция предобучения в том что хотя мы и хотим выучить visuomotor policies совместно end-to-end для обеих частей vision и control, низкоуровневые аспекты vision могут быть проинициализированы независимо.

![](https://raw.githubusercontent.com/RomanN91/end2end_visuomotor_policy/master/imgs/architecture.png)

[p_u_o]: http://chart.apis.google.com/chart?cht=tx&chl=\pi_\tau(u_t|o_t)
[p_u_x]: http://chart.apis.google.com/chart?cht=tx&chl=p_i(u_t|x_t)
[x]: http://chart.apis.google.com/chart?cht=tx&chl=x_t
[o]: http://chart.apis.google.com/chart?cht=tx&chl=o_t



