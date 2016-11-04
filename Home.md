# VichUploader Multiple Image upload

In questo wiki scrivo come ho creato un Bundle per la gestione dei Media di un'applicazione.
Utilizzando VichUploader Bundle ho creato un piccolo Bundle per il caricamento di immagini in una directory
con riferimento in una Entity.

Ho utilizzato una semplice Form Collection per l'inserimento di più files.

# Entity

`

	namespace MediaBundle\Entity;

	use Doctrine\Common\Collections\ArrayCollection;

	use Doctrine\ORM\Mapping as ORM;
	use FOS\RestBundle\Controller\Annotations\Post;
	use Symfony\Component\HttpFoundation\File\File;
	use Vich\UploaderBundle\Mapping\Annotation as Vich;


	/**
	 * @ORM\Table
	 * @ORM\Entity
	 * @ORM\Entity(repositoryClass="MediaBundle\Repository\MediaRepository")
	 * @Vich\Uploadable
	 */
	class Media
	{
		/**
		 * @ORM\Id
		 * @ORM\Column(type="integer")
		 * @ORM\GeneratedValue(strategy="AUTO")
		 */
		private $id;


		/**
		 *
		 * @Vich\UploadableField(mapping="media_image", fileNameProperty="imageName")
		 * @var File
		 */
		private $imageFile;

		/**
		 * @ORM\Column(type="string", length=255)
		 * @var string
		 */
		private $imageName;

		/**
		 * @var \DateTime
		 *
		 * @ORM\Column(type="date", nullable=true)
		 */
		protected $update_at;

		/**
		 * @return int
		 */
		public function getId()
		{
			return $this->id;
		}


		/**
		 * If manually uploading a file (i.e. not using Symfony Form) ensure an instance
		 * of 'UploadedFile' is injected into this setter to trigger the  update. If this
		 * bundle's configuration parameter 'inject_on_load' is set to 'true' this setter
		 * must be able to accept an instance of 'File' as the bundle will inject one here
		 * during Doctrine hydration.
		 *
		 * @param File|\Symfony\Component\HttpFoundation\File\UploadedFile $image
		 *
		 * @return Media
		 */
		public function setImageFile(File $image = null)
		{
			$this->imageFile = $image;


			if ($image) {

				$this->update_at = new \DateTime();
			}

			return $this;

		}
		
		public function setImage($images)
		{

			foreach($images as $image){

				$this->setImageFile($image->getImageFile());

			}

		}
		/**
		 * @return File|null
		 */
		public function getImage()
		{
			return;
		}
		/**
		 * @return File|null
		 */
		public function getImageFile()
		{
			return $this->imageFile;
		}

		/**
		 * @param string $imageName
		 *
		 * @return Media
		 */
		public function setImageName($imageName)
		{
			$this->imageName = $imageName;

			return $this;
		}

		/**
		 * @return string|null
		 */
		public function getImageName()
		{
			return $this->imageName;
		}



		/**
		 * Set updateAt
		 *
		 * @param \DateTime $updateAt
		 *
		 * @return Media
		 */
		public function setUpdateAt($updateAt)
		{
			$this->update_at = $updateAt;

			return $this;
		}

		/**
		 * Get updateAt
		 *
		 * @return \DateTime
		 */
		public function getUpdateAt()
		{
			return $this->update_at;
		}

	}`

# I FORM
`

	namespace MediaBundle\Form;
	
	use Symfony\Component\Form\AbstractType;
	use Symfony\Component\Form\CallbackTransformer;
	use Symfony\Component\Form\Extension\Core\Type\ChoiceType;
	use Symfony\Component\Form\FormBuilderInterface;
	use Symfony\Component\OptionsResolver\OptionsResolver;
	use Vich\UploaderBundle\Form\Type\VichImageType;
	use Symfony\Component\HttpFoundation\File\File;

	class MediaType extends AbstractType
	{
		/**
		 * @param FormBuilderInterface $builder
		 * @param array                $options
		 */
		public function buildForm(FormBuilderInterface $builder, array $options)
		{

			$builder

				->add('imageFile', VichImageType::class,
					[
						'allow_delete'  => true,
						'download_link' => false,
						'required'      => true,

						"attr" => [
							"accept"   => "image/*",
							"multiple" => false,
						],

					])

				;

		}


		/**
		 * @param OptionsResolver $resolver
		 */
		public function configureOptions(OptionsResolver $resolver)
		{
			$resolver->setDefaults([
				'data_class' => 'MediaBundle\Entity\Media',
			]);
		}
	}
`
`<?php

	namespace MediaBundle\Form;
	
	use MediaBundle\Form\DataTransformer\MultipleImageTransformer;
	use Symfony\Component\Form\AbstractType;
	use Symfony\Component\Form\FormBuilderInterface;
	use Symfony\Component\OptionsResolver\OptionsResolver;
	use Vich\UploaderBundle\Form\Type\VichImageType;
	use Symfony\Component\HttpFoundation\File\File;

	class MediaImageType extends AbstractType
	{
		/**
		 * @param FormBuilderInterface $builder
		 * @param array                $options
		 */
		public function buildForm(FormBuilderInterface $builder, array $options)
		{

			$builder

				->add('image','collection',[
					'entry_type'=> MediaType::class,
					'allow_add' => true,
					'by_reference' => false

				])


			;

		}


		/**
		 * @param OptionsResolver $resolver
		 */
		public function configureOptions(OptionsResolver $resolver)
		{
			$resolver->setDefaults([
				'data_class' => 'MediaBundle\Entity\Media',
			]);
		}
	}
`

# Controller

`public function createMedia(Request $request)
		{
			$media = new Media();

			$form = $this->createForm(new MediaImageType(), $media);

			$form->handleRequest($request);


			if ($form->isValid()) {
					foreach($form->get('image')->getData() as $image){

						$this->get('media.repository.image')->add($image);
					}




				return new RedirectResponse($this->generateUrl('media_list'));
			}

			return $this->render($this->container->getParameter('admin_theme') . '/media/media_create.html.twig', [
				'form' => $form->createView(),
			]);
		}`
# View

`{{ form_start(form) }}

                        <ul class="tags" data-prototype="{{ form_widget(form.image.vars.prototype)|e('html_attr') }}">

</ul>

                        <input class="btn btn-primary btn-embossed" type="submit" value="salva">
                        {{ form_end(form) }}

<script>


        var $collectionHolder;

        // setup an "add a tag" link
        var $addTagLink = $('<a href="#" class="add_tag_link">Add a tag</a>');
        var $newLinkLi = $('<li></li>').append($addTagLink);

        jQuery(document).ready(function() {
            // Get the ul that holds the collection of tags
            $collectionHolder = $('ul.tags');

            // add the "add a tag" anchor and li to the tags ul
            $collectionHolder.append($newLinkLi);

            // count the current form inputs we have (e.g. 2), use that as the new
            // index when inserting a new item (e.g. 2)
            $collectionHolder.data('index', $collectionHolder.find(':input').length);

            $addTagLink.on('click', function(e) {
                // prevent the link from creating a "#" on the URL
                e.preventDefault();

                // add a new tag form (see next code block)
                addTagForm($collectionHolder, $newLinkLi);
            });
        });

        function addTagForm($collectionHolder, $newLinkLi) {
            // Get the data-prototype explained earlier
            var prototype = $collectionHolder.data('prototype');

            // get the new index
            var index = $collectionHolder.data('index');

            // Replace '__name__' in the prototype's HTML to
            // instead be a number based on how many items we have
            var newForm = prototype.replace(/__name__/g, index);

            // increase the index with one for the next item
            $collectionHolder.data('index', index + 1);

            // Display the form in the page in an li, before the "Add a tag" link li
            var $newFormLi = $('<li></li>').append(newForm);
            $newLinkLi.before($newFormLi);
        }


    </script>
`